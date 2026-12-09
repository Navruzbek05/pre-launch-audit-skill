# Паттерны поиска по стекам

Шпаргалка с конкретными командами и файлами для каждого пункта чек-листа из `SKILL.md`. Используй её как стартовую точку — реальная структура проекта может отличаться, дополняй поиск по контексту.

Условные обозначения путей: `<root>` — корень репозитория.

---

## П.1 — Изоляция данных пользователей по UUID

**NestJS / Express / Prisma**
```bash
grep -rn "userId" --include="*.ts" src/ | grep -i "where"
grep -rn "@UseGuards" --include="*.ts" src/
grep -rn "ctx.user\|req.user\|currentUser" --include="*.ts" src/
```
Проверь контроллеры с роутами `:id` — есть ли в сервисном слое фильтр по `userId`/`ownerId` при `findOne`, `update`, `remove`.

**FastAPI / SQLAlchemy**
```bash
grep -rn "Depends(get_current_user)" --include="*.py" app/
grep -rn "\.filter(" --include="*.py" app/ | grep -i "user_id\|owner_id"
```
Для каждого роута `@router.get/put/delete("/{id}")` проверь, фильтруется ли запрос по `current_user.id`.

**Supabase**
```bash
grep -rn "RLS\|row level security\|auth.uid()" -i .
find . -path "*supabase/migrations*" -name "*.sql"
```
Если в проекте Supabase — проверь RLS-политики в SQL-миграциях: `auth.uid() = user_id` в `USING`/`WITH CHECK`.

---

## П.2 — TTL ссылок на сброс пароля (30 минут)

```bash
grep -rni "reset.*token\|resetPassword\|forgot.*password" --include="*.ts" --include="*.py" .
grep -rni "expiresIn\|expires_at\|expiry\|EX \|setex\|exp:" --include="*.ts" --include="*.py" .
```
- В Node/NestJS — искать `jwt.sign(..., { expiresIn: '30m' })` или поле `resetTokenExpiresAt`.
- В Python — искать `timedelta(minutes=30)`, поле `reset_token_expires_at`.
- Если используется Redis — искать `SETEX key 1800 ...` или `redis.set(key, value, ex=1800)`.
- Supabase Auth — искать конфиг `auth.email.otp_exp` / `mailer_otp_exp` в `supabase/config.toml`.

---

## П.3 — Валидация и санитизация ввода (SQLi/XSS)

**Валидация (наличие схем)**
```bash
grep -rln "class-validator\|@IsString\|@IsEmail\|@IsUUID" --include="*.ts" src/
grep -rln "BaseModel" --include="*.py" app/   # Pydantic
grep -rln "z\.object\|z\.string()" --include="*.ts" .   # Zod
```
Сверь список DTO/схем со списком эндпоинтов — есть ли непокрытые.

**Raw SQL / SQL-инъекции**
```bash
grep -rniE "SELECT .* \+ |INSERT .* \+ |f\"SELECT|f'SELECT|`SELECT.*\$\{" --include="*.ts" --include="*.py" .
grep -rn "\.raw(\|execute(f\"\|execute(f'" --include="*.py" .
```
Любая строковая конкатенация/f-строка/template literal с переменной внутри SQL — потенциальная инъекция.

**XSS**
```bash
grep -rn "dangerouslySetInnerHTML\|v-html\|innerHTML =" --include="*.tsx" --include="*.jsx" --include="*.vue" .
grep -rln "DOMPurify\|sanitize-html" .
```

---

## П.4 — Ограничение CORS

```bash
grep -rni "cors" --include="*.ts" --include="*.py" --include="*.js" .
grep -rn "origin" --include="*.ts" --include="*.py" . | grep -i cors
grep -rn "Access-Control-Allow-Origin" -r .
```
- NestJS: `app.enableCors({ origin: [...] })` в `main.ts`.
- FastAPI: `app.add_middleware(CORSMiddleware, allow_origins=[...])`.
- Next.js: `next.config.js` → `async headers()`.
- nginx (если в репо): `add_header Access-Control-Allow-Origin ...;` в `*.conf`.

Обрати внимание на `'*'`, `true`, или значения, читаемые из `process.env`/`os.environ` без дефолта — для них статус ⚠️, если реальное значение не проверяемо.

---

## П.5 — Rate Limiting

```bash
grep -rni "throttler\|rate.?limit\|slowapi\|limiter" --include="*.ts" --include="*.py" --include="*.json" .
find . -name "nginx*.conf" -exec grep -l "limit_req" {} \;
```
- NestJS: пакет `@nestjs/throttler`, декоратор `@Throttle(...)`, `ThrottlerModule.forRoot(...)`.
- Express: `express-rate-limit`, `app.use(rateLimit({...}))`.
- FastAPI: `slowapi`, декоратор `@limiter.limit("5/minute")`.
- Проверь отдельно роуты `/login`, `/register`, `/forgot-password`, `/reset-password` — есть ли там более строгие лимиты, чем глобальный.

---

## П.6 — Точечная индексация высоконагруженных полей

**Prisma**
```bash
grep -n "@@index\|@unique\|@id" prisma/schema.prisma
```

**SQL-миграции**
```bash
find . -path "*migrations*" -name "*.sql" -exec grep -l "CREATE INDEX\|UNIQUE" {} \;
grep -rn "CREATE INDEX" --include="*.sql" .
```

**SQLAlchemy**
```bash
grep -rn "index=True\|Index(" --include="*.py" app/
```

**Django**
```bash
grep -rn "indexes = \[" --include="*.py" .
```

После сбора списка индексов — найди в сервисном слое самые частые запросы (поиск по `findUnique`, `findFirst`, `.filter(`, `WHERE`, `ORDER BY`) и сопоставь поля фильтрации/сортировки со списком индексов. Особое внимание — полям `email`, `username`, foreign keys (`*_id`), полям, используемым в лентах (`created_at`, `status`).

---

## П.7 — Кастомные обработчики ошибок

**NestJS**
```bash
grep -rn "@Catch\|implements ExceptionFilter\|useGlobalFilters" --include="*.ts" src/
```

**FastAPI**
```bash
grep -rn "exception_handler\|add_exception_handler" --include="*.py" app/
grep -rn "DEBUG" --include="*.py" app/
```

**Express**
```bash
grep -rn "function.*err.*req.*res.*next\|(err, req, res, next)" --include="*.ts" --include="*.js" src/
```

**Next.js (App Router)**
```bash
find . -path "*/app/*" \( -name "error.tsx" -o -name "not-found.tsx" -o -name "global-error.tsx" \)
```

Проверь, что в production-режиме (`NODE_ENV === 'production'` / `not settings.DEBUG`) ответ не содержит поле `stack`/`trace`/полное сообщение исключения.

---

## П.8 — Логирование и алерты

```bash
grep -rni "winston\|pino\|loguru\|logging.getLogger\|new Logger(" --include="*.ts" --include="*.py" .
grep -rni "sentry\|SENTRY_DSN\|datadog\|bugsnag" -r .
grep -rni "sendMessage.*chat_id\|bot.send_message\|TELEGRAM_.*CHAT_ID" --include="*.py" --include="*.ts" .
```
Последняя команда — частый у небольших команд паттерн алертинга через Telegram-бота при критических ошибках (например, в `except Exception` блоках или глобальных error handler'ах).

---

## П.9 — Blue-Green Deployment / мгновенный rollback

```bash
find .github/workflows .gitlab-ci.yml -type f 2>/dev/null
grep -rni "rollback\|blue.green\|canary" .github/ .gitlab-ci.yml DEPLOYMENT.md README.md 2>/dev/null
find . -name "vercel.json" -o -name "railway.json" -o -name "fly.toml" -o -name "*.k8s.yaml"
grep -rni "strategy\|RollingUpdate\|BlueGreen" --include="*.yaml" --include="*.yml" k8s/ 2>/dev/null
```
- Если используется Vercel/Railway/Render — эти платформы по умолчанию поддерживают атомарные деплои и instant rollback к предыдущей версии через UI/CLI. Проверь, упомянут ли этот процесс в `README.md`/`DEPLOYMENT.md` как часть релизного флоу — если нет, статус ⚠️, а не ✅.
- Для self-hosted Docker — наличие `docker-compose.yml` с одним сервисом и без версионирования образов (`:latest`) обычно означает отсутствие безопасного rollback (статус ❌ или ⚠️, в зависимости от наличия тегов версий и истории образов в registry).
