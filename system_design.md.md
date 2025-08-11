# System Design Document (SDD) — RemMedy (pharma-box)


## 1. Краткое описание

RemMedy — медицинское приложение-напоминалка. Пользователь сканирует или добавляет лекарство, система отправляет уведомления (email/push) о скором окончании срока годности.


## 2. Состав и архитектурный обзор

- Монолит на Spring Boot (Java 17+)
- REST API (Spring Web MVC)
- Persistence: Spring Data JPA + PostgreSQL
- Scheduler: Spring Scheduling (@Scheduled) для напоминаний
- Email: JavaMailSender (SMTP)
- Миграции: Liquibase (файлы в resources/db)


### 2.1 Компонентная диаграмма

```mermaid
graph LR
  Client["Client (Mobile/Web)"] -->|HTTP REST| API["Spring Boot REST API"]
  API --> Controllers["Controller Layer"]
  Controllers --> Services["Service Layer"]
  Services --> Repos["Repository Layer (Spring Data JPA)"]
  Repos --> Postgres[("(PostgreSQL DB)")]
  Services --> Scheduler["Scheduler (@Scheduled)"]
  Scheduler -->|SMTP| SMTP["SMTP Mail Server"]
  Scheduler -->|Push API| Push["Push Notification Service (optional)"]
  API --> Swagger["OpenAPI / Swagger UI"]
```


## 3. Пакеты и ключовые файлы

- controller: 5 файлов
- service: 10 файлов
- entity: 4 файлов
- repository: 4 файлов
- dto: 9 файлов


### Основные контроллеры и эндпоинты

#### MedicineController.java (base: `/medicines`)

- **PostMapping** `/medicines/` → `ResponseEntity<MedicineDto>` (метод `create`)

- **GetMapping** `/medicines/user/{userId}` → `ResponseEntity<List<MedicineDto>>` (метод `getByUser`)

- **GetMapping** `/medicines/{id}` → `ResponseEntity<MedicineDto>` (метод `getById`)

- **PutMapping** `/medicines/{id}` → `ResponseEntity<MedicineDto>` (метод `update`)

- **DeleteMapping** `/medicines/{id}` → `ResponseEntity<Void>` (метод `delete`)



#### NotificationSettingController.java (base: `/notification-settings`)

- **PostMapping** `/notification-settings/` → `NotificationSettingDto` (метод `createOrUpdate`)



#### ReminderController.java (base: `/reminders`)

- **GetMapping** `/reminders/` → `List<ReminderDto>` (метод `getAll`)



#### TestMailController.java (base: ``)

- **GetMapping** `/test-email` → `String` (метод `sendTestEmail`)



#### UserController.java (base: `/users`)

- **PostMapping** `/users/` → `ResponseEntity<UserDto>` (метод `create`)

- **GetMapping** `/users/` → `ResponseEntity<List<UserDto>>` (метод `getAll`)

- **GetMapping** `/users/{id}` → `ResponseEntity<UserDto>` (метод `getById`)

- **PutMapping** `/users/{id}` → `ResponseEntity<UserDto>` (метод `update`)

- **DeleteMapping** `/users/{id}` → `ResponseEntity<Void>` (метод `delete`)



## 4. Сущности и ER-диаграмма

Ниже перечислены сущности и ключевые поля:


### Medicine

- id : UUID

- name : String

- addedAt : LocalDate

- expirationDate : LocalDate

- barcode : String

- frontImageUrl : String

- user : User



### NotificationSetting

- id : UUID

- notifyByEmail : boolean

- notifyByPush : boolean

- daysBefore : int

- user : User



### Reminder

- id : UUID

- notifyAt : LocalDateTime

- sent : boolean

- medicine : Medicine

- user : User



### User

- id : UUID

- name : String

- email : String

- password : String



### ER-диаграмма

```mermaid
erDiagram
    USERS {
        UUID id PK
        string name
        string email
    }
    MEDICINES {
        UUID id PK
        string name
        date added_at
        date expiration_date
        UUID user_id FK
    }
    NOTIFICATION_SETTINGS {
        UUID id PK
        boolean notify_by_email
        boolean notify_by_push
        integer days_before
        UUID user_id FK
    }
    REMINDERS {
        UUID id PK
        UUID medicine_id FK
        UUID user_id FK
        datetime notify_at
        boolean sent
    }

    USERS ||--o{ MEDICINES : owns
    USERS ||--o{ REMINDERS : has
    USERS ||--o{ NOTIFICATION_SETTINGS : has
    MEDICINES ||--o{ REMINDERS : triggers
```


## 5. Основные сценарии

### 5.1 Создание лекарства (Client -> API -> DB)

```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant Service
    participant Repo
    participant DB
    Client->>Controller: POST /medicines (CreateMedicineDto + image)
    Controller->>Service: create(dto)
    Service->>Repo: save(Medicine)
    Repo->>DB: INSERT
    DB-->>Repo: OK
    Repo-->>Service: savedEntity
    Service-->>Controller: MedicineDto
    Controller-->>Client: 201 Created
```


### 5.2 Планировщик отправляет уведомления

```mermaid
sequenceDiagram
    participant Scheduler
    participant ReminderService
    participant MedicineRepo
    participant MailService
    participant ReminderRepo

    Scheduler->>ReminderService: runScheduledCheck()
    ReminderService->>MedicineRepo: find medicines expiring within X days
    MedicineRepo-->>ReminderService: list
    ReminderService->>MailService: sendEmail(user.email, subj, text)
    MailService-->>SMTP: SMTP send
    MailService-->>ReminderService: OK
    ReminderService->>ReminderRepo: save(Reminder sent=true)
```


## 6. Миграции и схема БД

- Проект содержит Liquibase миграции в `src/main/resources/db` (changelog-master.yaml и remmedy.yaml).
- В `application.properties` установлено `spring.jpa.hibernate.ddl-auto=validate`, значит схема должна соответствовать миграциям при запуске.


## 7. Безопасность

- В проекте есть DTO для авторизации (`LoginRequestDto`, `JwtResponseDto`), но конфигурация Spring Security пока не добавлена.
- Что здесь должно быть:
  - Использовать BCrypt для хеширования паролей
  - Настройка `SecurityFilterChain` и `UserDetailsService` для JWT
  - Доступ к `/v3/api-docs/**` и `/swagger-ui/**` Swagger дока


## 8. Операционные недостатки (пока что :) )

- Планировщик запускается внутри приложения: при масштабировании нужно обеспечить single-run (leader election) или вынести задания во внешний сервис
- Email зависит от внешнего SMTP: добавить ретраи и мониторинг
- Добавить Actuator и метрики для мониторинга


## 9. Тестирование

- Будут написаны unit-тесты (Mockito) и интеграционные тесты с TestСontainers(Postgres) для проверки миграций и репозиториев


## 10. Развёртывание

- Здесь будет Dockerfile и docker-compose.yml с Postgres и переменными окружения
