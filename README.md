# Централизованное управление секретами в Kubernetes

Методика управления секретами для систем оркестрации контейнеров на базе **HashiCorp Vault**, **SOPS** и **GitLab CI/CD**. Описывает полный жизненный цикл секрета — от зашифрованного хранения в Git до автоматической доставки в поды без использования статических токенов.

---

## Проблема

Стандартный механизм Kubernetes Secrets имеет ряд ограничений:

- Секреты хранятся в `etcd` в формате **base64** (кодирование, не шифрование)
- Отсутствует **аудит** доступа к секретам
- Нет встроенной **автоматической ротации**
- Сложно настроить **гранулярный доступ** на уровне сервиса

Существующие инструменты решают отдельные части задачи, но единой методики, связывающей их в сквозной процесс, нет.

---

## Архитектура

Методика охватывает три уровня управления секретами:

| Уровень | Задача | Инструмент |
|---------|--------|-----------|
| **Управление** | Безопасное создание, обновление, удаление | SOPS + age |
| **Хранение** | Аутентификация, политики, аудит, ротация | HashiCorp Vault |
| **Доставка** | Передача секретов в поды | Vault Agent Injector |

```
Инженер
   │
   ├─► Редактирует secrets/prod/api/db.enc.yaml (SOPS)
   ├─► Merge Request → code review → merge
   │
GitLab CI/CD
   │
   ├─► Аутентификация в Vault (Kubernetes Auth, без статических токенов)
   ├─► Расшифровка (sops -d) → запись в Vault (vault kv put)
   │   └─► Vault Audit Log фиксирует операцию
   │
HashiCorp Vault
   │
   └─► Vault Agent Sidecar доставляет секрет в под
       └─► Приложение читает /vault/secrets/db
```

---

## Компоненты и точки адаптации

Методика описывает референсную архитектуру. Каждый компонент может быть заменён:

| Компонент | В методике | Альтернатива | Когда менять |
|-----------|-----------|-------------|--------------|
| Хранилище | HashiCorp Vault | AWS Secrets Manager, Azure Key Vault | Работа в конкретном облаке |
| Шифрование | SOPS + age | SOPS + AWS/GCP KMS | Требуется управляемый HSM |
| CI/CD | GitLab CI | GitHub Actions, Jenkins | В зависимости от платформы |
| Доставка | Vault Agent Injector | External Secrets Operator | Приложения ожидают K8s Secrets |

---

## Этап 1. Организация хранилища

### Структура путей

Секреты организуются по иерархии `secret/{environment}/{service}/`:

```
secret/prod/api/db
secret/staging/api/db
secret/prod/worker/redis
```

### Политики доступа

Принцип минимальных привилегий — отдельная политика на каждую роль:

```hcl
# Приложение — только чтение своих секретов
path "secret/data/prod/api/*" {
  capabilities = ["read"]
}
```

### Аутентификация через Kubernetes Auth

Ни один компонент не использует статические токены. Поды и CI/CD-раннеры аутентифицируются через JWT-токен ServiceAccount:

```bash
vault write auth/kubernetes/role/api-prod \
    bound_service_account_names=api-serviceaccount \
    bound_service_account_namespaces=production \
    policies=api-prod-read \
    ttl=1h
```

---

## Этап 2. Управление секретами через Git

### Структура репозитория

Зеркалирует структуру Vault:

```
secrets-repo/
├── .sops.yaml              # правила шифрования и список участников
├── .gitlab-ci.yml          # пайплайн синхронизации
├── CODEOWNERS              # разграничение ответственности
└── secrets/
    ├── prod/api/db.enc.yaml
    └── staging/api/db.enc.yaml
```

### Шифрование SOPS + age

**age** — асимметричное шифрование, у каждого участника пара ключей. **SOPS** шифрует значения, оставляя ключи открытыми:

```yaml
username: ENC[AES256_GCM,data:abc123==,...]
password: ENC[AES256_GCM,data:xyz789==,...]
sops:
    age:
        - recipient: age1ql3z7...   # публичный ключ участника
```

### Управление доступом

**Добавление участника:**
```bash
age-keygen -o ~/.age/key.txt          # генерация ключей
# публичный ключ → в .sops.yaml
sops updatekeys secrets/prod/api/db.enc.yaml
```

**CODEOWNERS** обеспечивает обязательный апрув для критичных окружений:
```
secrets/prod/     @devops-lead @security-team
secrets/staging/  @devops-team
secrets/dev/      @developers
```

---

## Этап 3. Синхронизация через CI/CD

Пайплайн запускается при merge в основную ветку и синхронизирует только изменённые секреты:

```yaml
sync-secrets:
  stage: sync
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      changes:
        - secrets/**/*.enc.yaml
  script:
    - export JWT=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
    - export VAULT_TOKEN=$(vault write -field=token auth/kubernetes/login
        role=secrets-writer jwt=$JWT)
    - CHANGED=$(git diff --name-only HEAD~1 HEAD -- 'secrets/**/*.enc.yaml')
    - |
      for file in $CHANGED; do
        vault_path=$(echo $file | sed 's|secrets/||; s|\.enc\.yaml||')
        sops -d "$file" | vault kv put "secret/$vault_path" -
      done
```

---

## Этап 4. Доставка секретов в приложения

Vault Agent Injector внедряет sidecar-контейнер через Mutating Webhook. Секреты передаются через **tmpfs** (только в памяти, не на диске):

```yaml
annotations:
  vault.hashicorp.com/agent-inject: "true"
  vault.hashicorp.com/role: "api-prod"
  vault.hashicorp.com/agent-inject-secret-db: "secret/data/prod/api/db"
  vault.hashicorp.com/agent-inject-template-db: |
    {{- with secret "secret/data/prod/api/db" -}}
    DATABASE_URL=postgresql://{{ .Data.data.username }}:{{ .Data.data.password }}@db:5432/app
    {{- end }}
```

Секрет доступен приложению по пути `/vault/secrets/db` как обычный файл. Приложение не знает о существовании Vault.

---

## Разграничение доступа

| Роль | Репозиторий | Vault | Может расшифровать |
|------|-------------|-------|-------------------|
| Разработчик | Чтение (структура без значений) | Нет | Нет |
| DevOps | Чтение и запись | Чтение своего окружения | Да |
| CI/CD раннер | Чтение | Запись (роль secrets-writer) | Да |
| Под приложения | Нет | Чтение своих секретов | — |

---

## Ключевые принципы

- **Zero Trust** — каждый запрос аутентифицируется, доверие не выдаётся по умолчанию
- **Без статических токенов** — аутентификация через Kubernetes Auth (JWT с коротким TTL)
- **Секреты вне etcd** — существуют только в памяти пода
- **Полный аудит** — каждая операция фиксируется в Vault Audit Log
- **Версионирование** — история изменений в Git с code review

---

## Отказоустойчивость

Для production рекомендуется HA-режим Vault на базе Raft-консенсуса: кластер из 3+ реплик с автоматическим переизбранием лидера при сбое. При недоступности Vault уже запущенные поды продолжают работать (секреты в tmpfs), новые поды не стартуют до восстановления — это предсказуемое и безопасное поведение.

---

## Стек технологий

`Kubernetes` · `HashiCorp Vault` · `SOPS` · `age` · `GitLab CI/CD` · `Vault Agent Injector`

---

## Лицензия

MIT