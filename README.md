``` mermaid
flowchart TD
    subgraph React["React"]
        direction TB
        R1["Компонент"] --> R2["RTK Query endpoint"]
        R2 --> R3["HTTP"]
        R3 --> R4["API"]
        R4 --> R5["RTK Query cache"]
        R5 --> R6["оновлений інтерфейс"]
    end

    subgraph Angular["Angular"]
        direction TB
        A1["Компонент"] --> A2["FitnessApiService / HttpClient"]
        A2 --> A3["API"]
        A3 --> A4["Signals компонента"]
        A4 --> A5["оновлений інтерфейс"]%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#1e2528', 'primaryTextColor': '#e0e0e0', 'primaryBorderColor': '#3b7a8c', 'lineColor': '#3b7a8c'}}}%%
erDiagram
    CATEGORIES {
        int id PK
        string name
        int sort_order
    }
    DISHES {
        int id PK
        int category_id FK
        string name
        string description
        int price_cents
        boolean is_available
    }
    MODIFIERS {
        int id PK
        int dish_id FK
        string name
        int price_cents
    }
    PICKUP_SLOTS {
        int id PK
        datetime starts_at
        int capacity
        boolean is_open
    }
    USERS {
        int id PK
        string name
        string email
        string role
    }
    SESSIONS {
        string token_hash PK
        string csrf_token
        int user_id FK
        int expires_at
    }
    ORDERS {
        int id PK
        int user_id FK
        int slot_id FK
        string status
        int total_cents
        string idempotency_key
    }
    ORDER_ITEMS {
        int id PK
        int order_id FK
        int dish_id FK
        string dish_name
        int unit_price_cents
        int quantity
    }
    ORDER_ITEM_MODIFIERS {
        int id PK
        int order_item_id FK
        string modifier_name
        int price_cents
    }
    RESTAURANT_SETTINGS {
        int id PK
        boolean accepting_orders
        string updated_at
    }

    CATEGORIES ||--o{ DISHES : "містить"
    DISHES ||--o{ MODIFIERS : "має"
    DISHES ||--o{ ORDER_ITEMS : "додається до"
    PICKUP_SLOTS ||--o{ ORDERS : "обраний для"
    USERS ||--o{ ORDERS : "оформлює"
    USERS ||--o{ SESSIONS : "має"
    ORDERS ||--o{ ORDER_ITEMS : "містить"
    ORDER_ITEMS ||--o{ ORDER_ITEM_MODIFIERS : "має"
    RESTAURANT_SETTINGS ||..o{ ORDERS : "регулює приймання"
    end
```
