# DisputeKZ — Архитектура системы (v0.3)

## Концепция

SaaS-платформа для управления диспутами в банках Казахстана.
Работает по модели Documentolog — банк получает ссылку, регистрируется,
подключает сотрудников и работает в браузере. Платформа заменяет ручной
учёт в Excel на единый интерфейс с маршрутизацией, шаблонами документов
и отслеживанием статусов.

**Бизнес-модель:** фиксированная подписка за банк в месяц.

---

## MVP Scope (v0.1)

| Параметр              | Значение                                          |
|-----------------------|---------------------------------------------------|
| Банков                | 1+ (мультитенант с первого дня)                   |
| Направление диспута   | Chargeback по картам (Visa/Mastercard)            |
| Пользователи          | Менеджер отделения, Менеджер ГО, Админ банка, Суперадмин |
| Шаблоны               | Банк загружает свои                               |
| Маршрут               | Фиксированный: Отделение → ГО → Ответ            |
| Подписка              | Фикс/месяц, ручное управление                    |

### Что входит в MVP

- [x] Мультитенантность (изоляция данных между банками)
- [x] Регистрация организации (банка) через суперадмина
- [x] Регистрация сотрудников через заявку с модерацией админом банка
- [x] Роли: суперадмин, админ банка, менеджер отделения, менеджер ГО
- [x] Управление отделениями (филиалами)
- [x] Создание диспута по шаблону (wizard-форма)
- [x] Генерация PDF из заполненной формы
- [x] Загрузка шаблонов банком
- [x] Загрузка вложений (скан подписанного документа)
- [x] Маршрутизация: отделение → ГО → ответ
- [x] State machine статусов с валидацией переходов
- [x] Дашборд с активными диспутами (раздельный по ролям)
- [x] Деактивация сотрудников (не удаление)
- [x] Аудит-лог действий пользователей
- [x] In-app уведомления (badge-счётчики)
- [x] Отчёты: KPI за период + готовые выгрузки в Excel/PDF

### Что НЕ входит в MVP

- Интеграция с АБС/процессингом
- ЭЦП клиента, удостоверение по коду eGov, подача из мобильного приложения банка — **обязательны сразу после MVP**, см. раздел «Обязательно после MVP»
- SSO/LDAP
- SMS/Push уведомления
- Настраиваемые маршруты (кастомный workflow engine)
- SLA и автоэскалации
- Интеграция с кадровой системой банка
- Автоматическая биллинг-система (Stripe и т.д.)
- Конструктор произвольных отчётов (в MVP — фиксированный набор)

---

## Технологический стек

```
┌─────────────────────────────────────────────┐
│                Frontend                      │
│          Next.js 16 (App Router)            │
│          Tailwind CSS + shadcn/ui           │
│          TypeScript                         │
└──────────────┬──────────────────────────────┘
               │ REST API / Server Actions
┌──────────────▼──────────────────────────────┐
│                Backend                       │
│          Next.js API Routes                 │
│          Prisma ORM                         │
│          Сессии в БД (auth, см. ниже)       │
│          Zod (валидация)                    │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│                Database                      │
│          PostgreSQL                          │
│          (JSON-поля для форм шаблонов)      │
└─────────────────────────────────────────────┘

PDF:        @react-pdf/renderer
Файлы:      локальное хранилище / S3-совместимое (MinIO)
Хостинг:    Казахстанский ЦОД (PS Cloud / Kazteleport)
Деплой:     Docker + Docker Compose
```

### Почему этот стек

| Выбор                 | Причина                                                    |
|-----------------------|------------------------------------------------------------|
| **Next.js**           | Fullstack в одном проекте, SSR, API routes — один разработчик = один проект |
| **Tailwind + shadcn/ui** | Строгий банковский UI из коробки, кастомизируется        |
| **Prisma**            | Type-safe ORM, миграции, удобная работа с PostgreSQL       |
| **PostgreSQL**        | Надёжная СУБД, JSON-поля для гибких форм шаблонов          |
| **Сессии в БД** (вместо NextAuth) | Мгновенный выход при деактивации сотрудника; next-auth v5 всё ещё beta, а Credentials-провайдер не умеет отзывать JWT. SSO/LDAP добавляется поверх (OIDC) — сессии те же |
| **Zod**               | Валидация форм, API-запросов и JSON-полей шаблонов         |
| **@react-pdf/renderer** | Генерация PDF из React-компонентов                      |
| **Docker**            | Унифицированный деплой на любой инфраструктуре             |

---

## Роли и права

### Уровни ролей

```
Платформа (DisputeKZ)
  └── SUPER_ADMIN — ты, управляешь всей платформой

Организация (Банк)
  ├── ORG_ADMIN       — админ банка, управляет пользователями и шаблонами
  ├── HQ_MANAGER      — менеджер головного офиса, обрабатывает диспуты
  └── BRANCH_MANAGER  — менеджер отделения, создаёт диспуты
```

### Матрица прав

| Действие                        | SUPER_ADMIN | ORG_ADMIN | BRANCH_MANAGER | HQ_MANAGER |
|---------------------------------|:-----------:|:---------:|:--------------:|:----------:|
| Создавать организации           | ✅          | ❌        | ❌             | ❌         |
| Управлять подписками            | ✅          | ❌        | ❌             | ❌         |
| Видеть все организации          | ✅          | ❌        | ❌             | ❌         |
| Одобрять заявки на регистрацию  | ❌          | ✅        | ❌             | ❌         |
| Управлять пользователями банка  | ❌          | ✅        | ❌             | ❌         |
| Управлять отделениями           | ❌          | ✅        | ❌             | ❌         |
| Управлять шаблонами банка       | ❌          | ✅        | ❌             | ❌         |
| Создать диспут                  | ❌          | ❌        | ✅             | ❌         |
| Заполнить шаблон / скачать PDF  | ❌          | ❌        | ✅             | ❌         |
| Загрузить вложение              | ❌          | ❌        | ✅             | ✅         |
| Видеть свои диспуты             | ❌          | ❌        | ✅             | ❌         |
| Видеть входящие диспуты         | ❌          | ❌        | ❌             | ✅         |
| Взять в работу                  | ❌          | ❌        | ❌             | ✅         |
| Отправить ответ / вернуть       | ❌          | ❌        | ❌             | ✅         |
| Видеть все диспуты банка        | ❌          | ✅        | ❌             | ❌         |
| Видеть аудит-лог банка          | ❌          | ✅        | ❌             | ❌         |
| Видеть отчёты (весь банк)       | ❌          | ✅        | ❌             | ✅         |
| Видеть отчёты (своё отделение)  | ❌          | ✅        | ✅             | ✅         |

---

## Регистрация и авторизация

### Flow регистрации организации (банка)

```
1. Банк связывается с тобой (email/звонок)
2. SUPER_ADMIN создаёт Organization в системе
3. SUPER_ADMIN создаёт первого ORG_ADMIN для этого банка
4. ORG_ADMIN получает письмо с данными для входа
5. ORG_ADMIN заходит, создаёт отделения, ждёт заявки от сотрудников
```

### Flow регистрации сотрудника

```
1. Сотрудник заходит на сайт → «Регистрация»
2. Выбирает банк из списка (видит только названия)
3. Заполняет форму:
   - ФИО
   - Роль (менеджер отделения / менеджер ГО)
   - Отделение (из списка, если менеджер отделения)
   - Телефон
   - Email
   - Пароль
   - Номер приказа о приёме на работу
4. Отправляет заявку → статус «Ожидает подтверждения»
5. Видит экран: «Ваша заявка отправлена администратору. Ожидайте»
6. ORG_ADMIN получает уведомление → проверяет данные и номер приказа
7. ORG_ADMIN одобряет или отклоняет заявку
8. Сотрудник получает email → может войти (или отказ с причиной)
```

### Flow увольнения сотрудника (MVP)

```
1. Банк уведомляет ORG_ADMIN (вне системы)
2. ORG_ADMIN заходит в панель → находит сотрудника → деактивирует
3. Сотрудник не может войти, но все его данные сохранены
```

> **Важно:** не удалять, а деактивировать (`isActive: false`).
> У сотрудника есть диспуты, комментарии, аудит-лог — удаление разрушит связи.

---

## Статусы диспута (State Machine)

```
                                    ┌──────────────────────┐
                                    │                      │
  [DRAFT] ──создан──▶ [SUBMITTED]   │                      │
                          │         │                      │
                     отправлен в ГО │                      │
                          │         │                      │
                          ▼         │                      │
                    [IN_REVIEW]     │                      │
                    │    │    │     │                      │
               одобрен  возврат  отмена                    │
                 │       │       │                         │
                 ▼       ▼       ▼                         │
            [APPROVED] [RETURNED] [CANCELLED]              │
                 │       │                                 │
            исполнен  доработка                            │
                 │       │                                 │
                 ▼       └────────── повторно ─────────────┘
            [COMPLETED]
```

### Допустимые переходы (state-machine.ts)

| Из            | В             | Кто может                | Действие                     |
|---------------|---------------|--------------------------|------------------------------|
| `DRAFT`       | `SUBMITTED`   | BRANCH_MANAGER           | Отправить на рассмотрение    |
| `DRAFT`       | `CANCELLED`   | BRANCH_MANAGER           | Отменить черновик            |
| `SUBMITTED`   | `IN_REVIEW`   | HQ_MANAGER               | Взять в работу               |
| `SUBMITTED`   | `CANCELLED`   | BRANCH_MANAGER           | Отменить до взятия в работу  |
| `IN_REVIEW`   | `APPROVED`    | HQ_MANAGER               | Одобрить                     |
| `IN_REVIEW`   | `RETURNED`    | HQ_MANAGER               | Вернуть на доработку         |
| `IN_REVIEW`   | `CANCELLED`   | HQ_MANAGER               | Отменить (ошибка, дубль)     |
| `RETURNED`    | `SUBMITTED`   | BRANCH_MANAGER           | Отправить повторно           |
| `RETURNED`    | `CANCELLED`   | BRANCH_MANAGER           | Отменить                     |
| `APPROVED`    | `COMPLETED`   | HQ_MANAGER               | Исполнен                     |

### Видимость статусов

| Статус       | Описание                      | Активен для              |
|--------------|-------------------------------|--------------------------|
| `DRAFT`      | Черновик                      | Менеджер отделения       |
| `SUBMITTED`  | Отправлен в ГО                | Менеджер ГО (входящие)   |
| `IN_REVIEW`  | В работе у менеджера ГО       | Оба                      |
| `APPROVED`   | Одобрен, ждёт исполнения      | Оба                      |
| `RETURNED`   | Возвращён на доработку        | Менеджер отделения       |
| `COMPLETED`  | Завершён                      | Уходит в архив           |
| `CANCELLED`  | Отменён                       | Уходит в архив           |

---

## Схема БД (Prisma)

> Рабочая схема — `prisma/schema.prisma`. Здесь — описание; при расхождении верна схема в коде.

```prisma
// ============================================================
// Организация (банк) — корень мультитенантности
// ============================================================

model Organization {
  id           String         @id @default(cuid())
  name         String         // Название банка
  bin          String?        @unique // БИН организации
  isActive     Boolean        @default(true)
  subscription Subscription?
  branches     Branch[]
  users        User[]
  templates    Template[]
  disputes     Dispute[]
  auditLogs    AuditLog[]
  registrationRequests RegistrationRequest[]
  createdAt    DateTime       @default(now())
  updatedAt    DateTime       @updatedAt
}

// ============================================================
// Подписка
// ============================================================

model Subscription {
  id             String       @id @default(cuid())
  organizationId String       @unique
  organization   Organization @relation(fields: [organizationId], references: [id])
  plan           String       @default("basic") // На будущее
  isActive       Boolean      @default(true)
  startsAt       DateTime
  expiresAt      DateTime?
  createdAt      DateTime     @default(now())
  updatedAt      DateTime     @updatedAt
}

// ============================================================
// Отделение (филиал)
// ============================================================

model Branch {
  id             String       @id @default(cuid())
  name           String       // «Отделение №5, ул. Абая»
  code           String?      // Внутренний код филиала
  organizationId String
  organization   Organization @relation(fields: [organizationId], references: [id])
  users          User[]
  disputes       Dispute[]
  createdAt      DateTime     @default(now())
  updatedAt      DateTime     @updatedAt

  @@unique([organizationId, code])
}

// ============================================================
// Пользователь
// ============================================================

model User {
  id             String       @id @default(cuid())
  email          String       @unique
  password       String       // bcrypt hash
  name           String       // ФИО
  phone          String?
  role           Role
  isActive       Boolean      @default(true)
  organizationId String?      // null для SUPER_ADMIN
  organization   Organization? @relation(fields: [organizationId], references: [id])
  branchId       String?      // null для ORG_ADMIN и HQ_MANAGER
  branch         Branch?      @relation(fields: [branchId], references: [id])
  orderNumber    String?      // Номер приказа о приёме
  disputes       Dispute[]    @relation("creator")
  assignments    Dispute[]    @relation("assignee")
  comments       Comment[]
  statusChanges  StatusHistory[]
  auditLogs      AuditLog[]
  createdAt      DateTime     @default(now())
  updatedAt      DateTime     @updatedAt
}

enum Role {
  SUPER_ADMIN
  ORG_ADMIN
  HQ_MANAGER
  BRANCH_MANAGER
}

// ============================================================
// Заявка на регистрацию
// ============================================================

model RegistrationRequest {
  id             String              @id @default(cuid())
  email          String
  name           String
  phone          String?
  password       String              // bcrypt hash (хранится до одобрения)
  role           Role                // Запрашиваемая роль
  branchId       String?             // Если BRANCH_MANAGER
  orderNumber    String              // Номер приказа о приёме
  organizationId String
  organization   Organization        @relation(fields: [organizationId], references: [id])
  status         RegistrationStatus  @default(PENDING)
  reviewedById   String?             // Кто одобрил/отклонил
  rejectionReason String?
  createdAt      DateTime            @default(now())
  updatedAt      DateTime            @updatedAt
}

enum RegistrationStatus {
  PENDING
  APPROVED
  REJECTED
}

// ============================================================
// Шаблон диспута
// ============================================================

model Template {
  id             String       @id @default(cuid())
  name           String       // «Заявление на chargeback»
  description    String?
  fields         Json         // Массив полей: [{name, type, label, required, options?}]
  organizationId String
  organization   Organization @relation(fields: [organizationId], references: [id])
  isActive       Boolean      @default(true)
  disputes       Dispute[]
  createdAt      DateTime     @default(now())
  updatedAt      DateTime     @updatedAt
}

// ============================================================
// Диспут
// ============================================================

model Dispute {
  id             String        @id @default(cuid())
  number         String        @unique // DSP-2026-000001 (sequence)
  status         DisputeStatus @default(DRAFT)
  templateId     String
  template       Template      @relation(fields: [templateId], references: [id])
  formData       Json          // Заполненные данные формы

  // Ключевые поля, вынесенные из formData — нужны для фильтров дашборда и отчётов
  channel        Channel       // Visa / Mastercard / POS / ATM / Internal
  amount         Decimal       @db.Decimal(18, 2) // Сумма спорной операции
  currency       String        @default("KZT")
  clientName     String        // ФИО клиента
  reasonCode     String?       // Reason code МПС (для chargeback)
  deadlineAt     DateTime?     // Срок ответа (для «Осталось дней» и SLA)
  outcome        DisputeOutcome? // Итог: выигран / проигран (для архива и отчётов)
  refundedAmount Decimal?      @db.Decimal(18, 2) // Сколько возвращено клиенту
  closedAt       DateTime?     // Когда ушёл в COMPLETED / CANCELLED

  branchId       String?       // Отделение-инициатор (отчёт «По отделениям»)
  branch         Branch?       @relation(fields: [branchId], references: [id])
  organizationId String
  organization   Organization  @relation(fields: [organizationId], references: [id])
  creatorId      String
  creator        User          @relation("creator", fields: [creatorId], references: [id])
  assigneeId     String?
  assignee       User?         @relation("assignee", fields: [assigneeId], references: [id])
  comments       Comment[]
  history        StatusHistory[]
  attachments    Attachment[]
  createdAt      DateTime      @default(now())
  updatedAt      DateTime      @updatedAt

  @@index([organizationId, status])
  @@index([organizationId, createdAt])
  @@index([branchId])
  @@index([creatorId])
  @@index([assigneeId])
}

enum Channel {
  VISA
  MASTERCARD
  POS
  ATM
  INTERNAL
}

enum DisputeOutcome {
  WON   // решён в пользу клиента
  LOST  // отклонён
}

enum DisputeStatus {
  DRAFT
  SUBMITTED
  IN_REVIEW
  APPROVED
  RETURNED
  COMPLETED
  CANCELLED
}

// ============================================================
// История статусов
// ============================================================

model StatusHistory {
  id         String         @id @default(cuid())
  disputeId  String
  dispute    Dispute        @relation(fields: [disputeId], references: [id])
  fromStatus DisputeStatus?
  toStatus   DisputeStatus
  userId     String
  user       User           @relation(fields: [userId], references: [id])
  comment    String?        // Причина возврата, комментарий при смене
  createdAt  DateTime       @default(now())
}

// ============================================================
// Комментарии
// ============================================================

model Comment {
  id        String   @id @default(cuid())
  text      String
  disputeId String
  dispute   Dispute  @relation(fields: [disputeId], references: [id])
  userId    String
  user      User     @relation(fields: [userId], references: [id])
  createdAt DateTime @default(now())
}

// ============================================================
// Вложения (сканы подписанных документов и т.д.)
// ============================================================

model Attachment {
  id        String   @id @default(cuid())
  filename  String   // Оригинальное имя файла
  path      String   // Путь в хранилище
  mimeType  String   // application/pdf, image/jpeg и т.д.
  size      Int      // Размер в байтах
  disputeId String
  dispute   Dispute  @relation(fields: [disputeId], references: [id])
  userId    String   // Кто загрузил
  user      User     @relation(fields: [userId], references: [id])
  createdAt DateTime @default(now())
}

// ============================================================
// Аудит-лог (все действия пользователей)
// ============================================================

model AuditLog {
  id             String       @id @default(cuid())
  action         String       // LOGIN, LOGOUT, DISPUTE_CREATED, PDF_DOWNLOADED, STATUS_CHANGED...
  entity         String?      // dispute, template, user...
  entityId       String?      // ID сущности
  details        Json?        // Дополнительные данные
  userId         String
  user           User         @relation(fields: [userId], references: [id])
  organizationId String?      // null — действие суперадмина на уровне платформы
  organization   Organization? @relation(fields: [organizationId], references: [id])
  ipAddress      String?
  createdAt      DateTime     @default(now())

  @@index([organizationId, createdAt])
  @@index([userId])
}
```

### Генерация номера диспута

Формат: `DSP-{YYYY}-{SEQUENCE}` — например `DSP-2026-000001`.

```sql
-- PostgreSQL sequence (создаётся в миграции)
CREATE SEQUENCE dispute_number_seq START 1;

-- При создании диспута
SELECT 'DSP-' || EXTRACT(YEAR FROM NOW()) || '-' ||
       LPAD(nextval('dispute_number_seq')::text, 6, '0');
```

---

## Структура страниц (UI/UX)

### Карта страниц

```
/                              → Лендинг (описание платформы)
/login                         → Вход
/register                      → Заявка на регистрацию (выбор банка → форма)
/pending                       → «Заявка на рассмотрении» (после регистрации)

/dashboard                     → Главная: активные диспуты (по роли)

/disputes/new                  → Создание диспута (wizard)
/disputes/[id]                 → Карточка диспута (статус, timeline, документы, вложения)
/disputes/[id]/pdf             → Предпросмотр и скачивание PDF
/disputes/archive              → Архив завершённых/отменённых
/reports                       → Отчёты: KPI за период + выгрузки (ORG_ADMIN, HQ_MANAGER, BRANCH_MANAGER — своё отделение)

/admin/requests                → Заявки на регистрацию (ORG_ADMIN)
/admin/users                   → Управление пользователями банка (ORG_ADMIN)
/admin/branches                → Управление отделениями (ORG_ADMIN)
/admin/templates               → Управление шаблонами диспутов (ORG_ADMIN)
/admin/audit                   → Аудит-лог (ORG_ADMIN)

/super/organizations           → Управление банками (SUPER_ADMIN)
/super/organizations/[id]      → Карточка банка (SUPER_ADMIN)
/super/subscriptions           → Управление подписками (SUPER_ADMIN)
```

### UI/UX принципы

1. **Dashboard — только активные.**
   Завершённые и отменённые уходят в архив.
   BRANCH_MANAGER видит свои диспуты. HQ_MANAGER видит входящие.
   ORG_ADMIN видит обзор по всему банку. Фильтры и поиск.

2. **Badge-счётчики в sidebar.**
   «Входящие (3)», «На доработке (1)», «Заявки на доступ (2)».
   Менеджер ГО видит, что его ждёт, не заходя на страницу.

3. **Карточка диспута — timeline + вкладки.**
   Вертикальная лента событий: кто создал, кто взял, комментарии,
   смена статуса. Вкладка «Документы» для вложений. Всё прозрачно.

4. **Создание — wizard (пошагово).**
   Шаг 1: выбор шаблона → Шаг 2: заполнение формы →
   Шаг 3: предпросмотр PDF → Шаг 4: отправка.
   Не перегружаем одну страницу.

5. **Предпросмотр PDF inline.**
   Менеджер должен увидеть ровно то, что распечатается.
   Не форму, а готовый PDF в браузере.

6. **Цветовая индикация статусов.**
   - Серый — черновик (DRAFT)
   - Синий — отправлен (SUBMITTED)
   - Жёлтый — в работе (IN_REVIEW)
   - Зелёный — одобрен (APPROVED)
   - Оранжевый — возврат (RETURNED)
   - Зелёный яркий — завершён (COMPLETED)
   - Красный — отменён (CANCELLED)

7. **Мобильная адаптивность.**
   Менеджеры в отделениях могут работать с планшетов.

8. **Пустые состояния (empty states).**
   Каждый список показывает понятное сообщение и действие,
   если данных нет: «У вас пока нет диспутов. Создать первый?»

---

## Tenant Isolation

> Реализовано в `src/lib/tenant.ts`: `orgScope(user)` даёт фильтр `{ organizationId }` для каждого запроса, `assertSameOrg(user, record)` проверяет уже загруженный объект. Суперадмин через `orgScope` данных банков не получает. Пример ниже — исходная идея.

Критически важный слой — автоматическая фильтрация по `organizationId`.

```typescript
// lib/tenant.ts — пример middleware

export async function withTenant<T>(
  userId: string,
  query: (organizationId: string) => Promise<T>
): Promise<T> {
  const user = await prisma.user.findUnique({
    where: { id: userId },
    select: { organizationId: true, role: true, isActive: true }
  });

  if (!user || !user.isActive) throw new Error("Access denied");
  if (user.role === "SUPER_ADMIN") {
    // Суперадмин — доступ ко всем данным
    return query("*");
  }
  if (!user.organizationId) throw new Error("No organization");

  return query(user.organizationId);
}
```

> **Правило:** каждый запрос к БД (кроме суперадмина) ОБЯЗАН содержать
> `WHERE organizationId = ...`. Забыть один раз = утечка данных.

---

## State Machine (lib/state-machine.ts)

```typescript
// Допустимые переходы статусов
const TRANSITIONS: Record<DisputeStatus, {
  to: DisputeStatus;
  roles: Role[];
}[]> = {
  DRAFT: [
    { to: "SUBMITTED", roles: ["BRANCH_MANAGER"] },
    { to: "CANCELLED", roles: ["BRANCH_MANAGER"] },
  ],
  SUBMITTED: [
    { to: "IN_REVIEW", roles: ["HQ_MANAGER"] },
    { to: "CANCELLED", roles: ["BRANCH_MANAGER"] },
  ],
  IN_REVIEW: [
    { to: "APPROVED", roles: ["HQ_MANAGER"] },
    { to: "RETURNED", roles: ["HQ_MANAGER"] },
    { to: "CANCELLED", roles: ["HQ_MANAGER"] },
  ],
  RETURNED: [
    { to: "SUBMITTED", roles: ["BRANCH_MANAGER"] },
    { to: "CANCELLED", roles: ["BRANCH_MANAGER"] },
  ],
  APPROVED: [
    { to: "COMPLETED", roles: ["HQ_MANAGER"] },
  ],
  COMPLETED: [],  // Терминальный статус
  CANCELLED: [],  // Терминальный статус
};

export function canTransition(
  from: DisputeStatus,
  to: DisputeStatus,
  role: Role
): boolean {
  return TRANSITIONS[from]?.some(
    t => t.to === to && t.roles.includes(role)
  ) ?? false;
}
```

---

## Структура проекта

```
disputekz/
├── docs/
│   └── ARCHITECTURE.md              # Этот файл
├── preview/                         # Standalone HTML для визуальной проверки
├── src/
│   ├── app/                         # Next.js App Router
│   │   ├── (public)/                # Публичные страницы
│   │   │   ├── page.tsx             # Лендинг
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── pending/
│   │   ├── (dashboard)/             # Защищённые страницы
│   │   │   ├── layout.tsx           # Sidebar + Header
│   │   │   ├── dashboard/
│   │   │   ├── reports/
│   │   │   ├── disputes/
│   │   │   │   ├── new/
│   │   │   │   ├── archive/
│   │   │   │   └── [id]/
│   │   │   │       └── pdf/
│   │   │   └── admin/
│   │   │       ├── requests/
│   │   │       ├── users/
│   │   │       ├── branches/
│   │   │       ├── templates/
│   │   │       └── audit/
│   │   ├── (super)/                 # Суперадмин
│   │   │   └── super/
│   │   │       ├── organizations/
│   │   │       └── subscriptions/
│   │   └── api/
│   │       ├── auth/
│   │       ├── disputes/
│   │       ├── templates/
│   │       ├── users/
│   │       ├── branches/
│   │       ├── registration-requests/
│   │       ├── organizations/
│   │       ├── attachments/
│   │       ├── reports/
│   │       └── audit/
│   ├── components/
│   │   ├── ui/                      # shadcn/ui компоненты
│   │   ├── disputes/                # Карточка, wizard, timeline
│   │   ├── templates/               # Конструктор/рендер шаблонов
│   │   ├── admin/                   # Панель админа
│   │   └── layout/                  # Header, Sidebar, Badge
│   ├── lib/
│   │   ├── prisma.ts                # Prisma client
│   │   ├── auth.ts                  # NextAuth config
│   │   ├── tenant.ts                # Tenant isolation middleware
│   │   ├── state-machine.ts         # Допустимые переходы статусов
│   │   ├── pdf.ts                   # PDF generation
│   │   ├── audit.ts                 # Логирование действий
│   │   ├── validations.ts           # Zod-схемы
│   │   └── utils.ts
│   ├── services/                    # Бизнес-логика
│   │   ├── dispute.service.ts
│   │   ├── template.service.ts
│   │   ├── user.service.ts
│   │   ├── registration.service.ts
│   │   ├── report.service.ts
│   │   └── organization.service.ts
│   └── types/
│       └── index.ts
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts                      # Начальные данные: суперадмин
├── public/
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── next.config.js
```

### Архитектурные слои

```
┌─────────────────┐
│   Pages / UI    │  → Рендеринг, формы, навигация
├─────────────────┤
│  API Routes     │  → Валидация (Zod), auth-проверки
├─────────────────┤
│   Services      │  → Бизнес-логика, state machine, tenant isolation
├─────────────────┤
│  Prisma ORM     │  → Доступ к БД
├─────────────────┤
│  PostgreSQL     │  → Хранение данных
└─────────────────┘
```

> **Правило:** API routes не содержат бизнес-логику.
> Они валидируют вход (Zod), проверяют auth, вызывают service и возвращают ответ.
> Бизнес-логика живёт в `services/`.

---

## Безопасность (MVP минимум)

| Мера                         | Реализация                               |
|------------------------------|------------------------------------------|
| Хеширование паролей          | bcrypt (12 rounds)                       |
| Rate limiting на /login      | `lib/rate-limit.ts` (в памяти; при нескольких инстансах — Redis/PG) |
| Сессии                       | Только в БД, cookie httpOnly + SameSite=Lax + Secure (prod), без продления |
| CSRF protection              | Встроено в Next.js Server Actions        |
| HTTPS                        | Обязательно (nginx/traefik proxy)        |
| Tenant isolation             | organizationId в каждом запросе          |
| Аудит-лог                    | Все критичные действия                   |
| Деактивация vs удаление      | Soft-delete через isActive               |
| Валидация JSON-шаблонов      | Zod-схема на уровне API                  |
| Файлы: проверка типа         | Whitelist MIME types (PDF, JPG, PNG)     |
| Файлы: ограничение размера   | Максимум 10 MB на файл                  |

---

## Деплой

### Docker Compose (production)

```yaml
version: "3.8"
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://user:pass@db:5432/disputekz
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET}
      NEXTAUTH_URL: https://disputekz.kz
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: disputekz
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    restart: unless-stopped

volumes:
  pgdata:
```

### Хостинг

Казахстанский ЦОД обязателен (персональные данные клиентов банков).
Варианты: PS Cloud, Kazteleport, VPS в Astana Hub.
Для разработки/демо — любой VPS с Docker.

---

## План реализации (поэтапно)

### Этап 1 — Фундамент (1-2 дня) ✅
- [x] Инициализация Next.js + TypeScript + Tailwind + shadcn/ui
- [x] Настройка Prisma + PostgreSQL + Docker Compose (БД для разработки)
- [x] Prisma-схема + миграции + seed (суперадмин; демо-банк по флагу `SEED_DEMO=1`)
- [x] Базовый layout: верхняя панель с навигацией (как в прототипе), заглушки разделов
- [x] `GET /api/health` — проверка приложения и БД

### Этап 2 — Авторизация (2-3 дня) ✅
- [x] Вход по email/паролю: сессии в БД (`Session`), в cookie — случайный токен, в БД — его SHA-256, срок 12 ч
- [x] Страница логина (ошибки, возврат на исходную страницу через `?next=`, защита от открытого редиректа)
- [x] Страница регистрации (заявка с выбором банка и отделения из БД)
- [x] Страница «ожидание одобрения»; вход с неодобренной заявкой ведёт туда же
- [x] `src/proxy.ts` (бывший middleware в Next 16): без cookie — на /login
- [x] RBAC: `lib/permissions.ts` (матрица прав) + `lib/dal.ts` (`requireUser`/`requireRole`/`requirePermission`)
- [x] Tenant isolation: `lib/tenant.ts` (`orgScope`, `assertSameOrg`)
- [x] Деактивация сотрудника или банка закрывает доступ сразу, без ожидания конца сессии
- [x] Ограничение попыток входа (5 на email / 30 на IP за 15 мин), аудит LOGIN/LOGOUT

### Этап 3 — Админ банка (2-3 дня) ✅
- [x] Панель заявок `/admin/requests`: одобрение (создаёт сотрудника с паролем из заявки) и отказ с причиной; вкладки «На рассмотрении / Одобренные / Отклонённые»
- [x] Сотрудники `/admin/users`: поиск, правка ФИО/телефона/должности/отделения, деактивация и возврат доступа, сброс пароля
- [x] Сброс пароля: временный пароль показывается админу один раз, сотрудник обязан сменить его при входе (`/change-password`); смена пароля доступна всем из шапки
- [x] Отделения `/admin/branches`: создание, правка, закрытие/открытие (без удаления — к отделению привязаны диспуты)
- [x] Счётчики в меню: «Заявки» (админ), «Входящие» (ГО), «Мои диспуты» — возвращённые на доработку (отделение)

Решения этапа:
- Новые сотрудники появляются только через заявки — ручного создания нет, удаления нет (только деактивация).
- Админ банка управляет менеджерами; администраторов банка ведёт суперадмин (этап 8).
- Закрыть отделение нельзя, пока в нём работают активные сотрудники.

### Этап 4 — Шаблоны (2-3 дня)
- [ ] CRUD шаблонов (ORG_ADMIN)
- [ ] Конструктор полей формы (JSON + Zod-валидация)
- [ ] Рендер формы по шаблону
- [ ] Настройка шаблона «требуется удостоверение личности клиента» (задел под цифровые документы eGov)

### Этап 5 — Диспуты (3-4 дня)
- [ ] Wizard создания диспута
- [ ] State machine (валидация переходов)
- [ ] Генерация PDF
- [ ] Загрузка вложений; отдельный тип вложения «Удостоверение личности», обязательный, если так задано в шаблоне
- [ ] Хранение вложений с персональными данными: шифрование, доступ по ролям, аудит просмотра и скачивания
- [ ] Карточка диспута с timeline
- [ ] Комментарии

### Этап 6 — Dashboard (2-3 дня)
- [ ] Список активных диспутов (по роли)
- [ ] Фильтры по статусу
- [ ] Поиск
- [ ] Архив завершённых/отменённых

### Этап 7 — Отчёты (2-3 дня)
- [ ] KPI за период: всего диспутов, доля решённых, среднее время, возвращено клиентам
- [ ] Сравнение с прошлым периодом (дельта)
- [ ] Выгрузки: SLA, структура по каналам, по отделениям, chargeback с reason code (Excel)
- [ ] Выгрузки: аудит и compliance (PDF), финансовая сводка (Excel)
- [ ] Ограничение по роли: менеджер отделения видит только своё отделение
- [ ] Экспорт списка диспутов с дашборда (Excel/CSV/PDF)

### Этап 8 — Суперадмин (1-2 дня)
- [ ] Управление организациями
- [ ] Управление подписками
- [ ] Создание ORG_ADMIN для банка

### Этап 9 — Полировка (2-3 дня)
- [ ] Аудит-лог (запись + просмотр)
- [ ] Мобильная адаптивность
- [ ] Empty states
- [ ] Email-уведомления (одобрение/отказ заявки)
- [ ] Тестирование

**Итого MVP: ~17-23 рабочих дня для соло-разработчика**

---

## Обязательно после MVP

Три функции, без которых продукт не закрывает главную боль банка — бумагу и ручную работу.
Реализуются следующими этапами сразу после MVP. Заявку на Smart Bridge подаём заранее,
параллельно разработке MVP: согласование долгое, одна информационная система покрывает
и цифровые документы, и подписание.

### А. Удостоверение личности клиента по коду из eGov Mobile

**Зачем:** удостоверение прикладывается к заявлению на диспут. Сейчас менеджер получает его
в системе банка и прикладывает вручную (или копирует бумажное).

**Как это устроено у государства** (правила с августа 2026, приказ МЦРИАП № 439/НҚ от 28.07.2026):
клиент в eGov Mobile нажимает «Предъявить документ», получает QR или короткий код (живёт не
больше 1 минуты) и диктует его менеджеру. Документ получает только информационная система,
подключённая к сервису цифровых документов, и только с согласия клиента.

**Реализация по шагам:**
1. *В MVP (этапы 4–5):* тип вложения «Удостоверение личности», обязательность задаётся в шаблоне.
   Менеджер прикладывает файл, полученный по коду в системе своего банка.
2. *Через банк:* система банка, получив удостоверение по коду, передаёт его в DisputeKZ по API.
   Получатель персональных данных — банк, отдельное подключение DisputeKZ не нужно.
3. *Цель:* поле «Код из eGov» в форме диспута → «Получить» → ФИО, ИИН и номер удостоверения
   заполняются сами, документ прикрепляется к заявлению. Код живёт минуту — ввод в один шаг.
   Нужно подключение к сервису цифровых документов через Smart Bridge (заявка от DisputeKZ
   или банка-партнёра; решить, кто юридически получатель персональных данных).

**Хранение:** только в РК, шифрование файлов, доступ по ролям, аудит каждого просмотра
и скачивания, срок хранения копии задаёт банк.

### Б. Электронное подписание заявления клиентом

**Зачем:** убрать цикл «распечатать → клиент подписал ручкой → отсканировать → вложить».

**Процесс:**
1. DisputeKZ формирует заявление (PDF) по шаблону.
2. Клиент подписывает: сканирует QR на экране менеджера в eGov Mobile или получает ссылку
   и подписывает удалённо.
3. Система проверяет подпись: сертификат НУЦ РК действителен, ИИН в сертификате совпадает
   с ИИН клиента из заявления/удостоверения.
4. В PDF добавляется лист подписания (подписант, ИИН, время, серийный номер сертификата);
   хранятся PDF и файл подписи (CMS).
5. Подписанное заявление уходит в головной офис.

**Способы подписи:**
| Способ | Статус |
|---|---|
| ЭЦП через eGov Mobile / eGov Business | Основной. ЭЦП НУЦ РК равнозначна собственноручной. Подключение — Smart Bridge «Цифровое подписание в приложениях eGov Mobile и eGov Business»; для быстрого прототипа — SIGEX |
| Код из SMS (OTP) | Только запасной и только по решению юристов банка: SMS привязан к номеру, а не к человеку, сила держится на договоре банка с клиентом |
| Бумага + скан | Крайний случай, остаётся как сейчас |

**Перед запуском:** юристы банка подтверждают, что внутренние правила принимают
электронно подписанное заявление на диспут.

### В. Подача заявления клиентом через мобильное приложение банка

**Зачем:** клиент открывает диспут сам, без визита в отделение и без менеджера.

**Сценарий:** клиент в приложении банка выбирает операцию → заполняет заявление →
подтверждает → бэкенд банка отправляет его в DisputeKZ по API → диспут создаётся сразу
в статусе `SUBMITTED` и попадает во «Входящие» головного офиса, минуя отделение.

**Инициатор:** вместо ФИО менеджера и отделения отображается **`USER IBFL`** — по нему
сразу видно, что заявление подано через мобильное приложение.

**Проектные решения:**
- `Dispute.source` — канал подачи: `BRANCH` (отделение) | `MOBILE_APP` (приложение банка).
  Фильтр на дашборде и разрез в отчётах («По каналам подачи», «По отделениям» — строка
  «Мобильное приложение»).
- Технический пользователь банка `USER IBFL` (роль `INTEGRATION`): не входит в интерфейс,
  работает только через API; он `creatorId` таких диспутов, `branchId = null`.
- API для банка: `POST /api/v1/disputes`, только сервер–сервер, отдельный ключ на банк + mTLS,
  ключ идемпотентности (номер обращения в приложении), проверка полей по шаблону банка.
- Подтверждение клиентом — средствами приложения банка (вход, OTP/биометрия); способ
  подтверждения сохраняется в диспуте. Дальше — ЭЦП через eGov Mobile по ссылке (функция Б).
- Обратная связь: уведомления (webhook) в бэкенд банка при смене статуса — клиент видит
  статус своего заявления в приложении.
- Статусы: для `MOBILE_APP` черновика нет, диспут сразу `SUBMITTED`.
  **Открыт вопрос «Вернуть на доработку»** — менеджера нет: запрос клиенту через приложение
  (webhook + ответ по API) или передача в отделение.

---

## Бэклог (после MVP)

| Фича                          | Приоритет | Описание                                          |
|-------------------------------|-----------|---------------------------------------------------|
| SSO/LDAP                      | Высокий   | Интеграция с AD банка                             |
| Настраиваемые маршруты        | Высокий   | Кастомный workflow engine                         |
| SLA и эскалации               | Высокий   | Автоматические дедлайны по Visa/MC правилам       |
| Интеграция с АБС              | Средний   | Подтягивать данные по транзакциям                 |
| SMS/Push уведомления           | Средний   | Оповещения о смене статуса                       |
| Конструктор отчётов            | Средний   | Произвольные срезы и графики поверх базовых отчётов |
| Интеграция с кадровой системой | Низкий    | Автоматическая деактивация при увольнении         |
| Автоматический биллинг         | Низкий    | Stripe/Kaspi Pay для подписок                    |
| Мобильное приложение для сотрудников | Низкий | Своё приложение DisputeKZ (React Native / PWA); не путать с подачей через приложение банка (раздел В) |

---

## Открытые вопросы

1. **Какой конкретный шаблон chargeback берём первым?**
   (Visa Dispute Resolution / Mastercard Chargeback — у каждой МПС свой формат)
2. **Хостинг для разработки** — VPS или локально через Docker?
3. **Домен** — disputekz.kz? dispute.kz?
4. **Подпись кодом из SMS** — делаем запасным вариантом или только ЭЦП через eGov Mobile? Решают юристы банка.
5. **Кто подаёт заявку на Smart Bridge** — DisputeKZ (своё ТОО/ИП) или банк-партнёр? От этого зависит, кто получатель персональных данных.
6. **Доработка диспутов из мобильного приложения** — кто дорабатывает, если менеджера нет: клиент через приложение или отделение?
