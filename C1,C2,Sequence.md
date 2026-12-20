C1
```mermaid
flowchart LR
    Client["Клиент / Мобильное приложение"]
    POS["Кассир / POS-терминал"]
    Shop["Интернет-магазин"]
    Sys(("Семейный бонусный аккаунт<br/>Loyalty Backend + Сервис баланса"))
    CRM["CRM / Сервис уведомлений"]
    Support["Поддержка / Back-office"]

    Client -->|"создание группы, приглашения, просмотр баланса и истории"| Sys
    POS -->|"идентификация клиента, запрос доступной суммы, списание"| Sys
    Shop -->|"начисление / списание через единый баланс"| Sys
    Sys -->|"уведомления о событиях: вступление, крупные списания"| CRM
    Sys -->|"карточка группы, история событий для споров"| Support
```
C2

```mermaid
flowchart TB
    POS["POS-терминал"]
    Mobile["Мобильное приложение"]
    Shop["Интернет-магазин"]
    Gateway["API Gateway"]
    Balance["Сервис баланса<br/>логика резервирования"]
    Redis[("Redis / Кэш<br/>для быстрой блокировки")]
    DB[("База данных<br/>PostgreSQL / SQL")]

    POS -->|"запрос списания"| Gateway
    Mobile -->|"баланс и группы"| Gateway
    Shop -->|"списание / начисление"| Gateway
    Gateway -->|"резервирование и подтверждение"| Balance
    Balance -->|"быстрая блокировка"| Redis
    Balance -->|"запись операции"| DB
```

Sequence - cписание бонусов на POS

```mermaid
sequenceDiagram
    actor Cashier as Кассир
    participant POS as POS-терминал
    participant API as API Gateway
    participant Balance as Сервис баланса
    participant DB as База данных

    Cashier->>POS: Идентификация клиента (телефон/карта)
    POS->>API: GET /balance (group_id, user_id)
    API->>Balance: Запрос доступной суммы
    Balance->>DB: SELECT available_amount
    DB-->>Balance: 500 бонусов
    Balance-->>API: 500 бонусов
    API-->>POS: Отобразить 500 бонусов

    Cashier->>POS: Ввод суммы к списанию (200)
    POS->>API: POST /reserve (amount=200)

    alt Сервис доступен
        API->>Balance: Резервирование
        Balance->>DB: UPDATE balance SET reserved = 200 (блокировка)
        DB-->>Balance: OK
        Balance-->>API: reservation_id (Успех)
        API-->>POS: Разрешить списание

        Cashier->>POS: Подтверждение покупки
        POS->>API: POST /confirm (reservation_id)
        API->>Balance: Подтверждение
        Balance->>DB: UPDATE balance SET reserved=0, deducted=200
        DB-->>Balance: OK
        Balance-->>API: Списание успешно
        API-->>POS: Печать чека

    else Сервис недоступен (Timeout > 2 сек)
        API-->>POS: Ошибка 503 (Сервис временно недоступен)
        POS-->>Cashier: Сообщение: «Сервис временно недоступен, попробуйте позже»
        Note over POS,DB: Операция отклонена, списание не выполнено (Fallback по ТЗ)
    end
```
