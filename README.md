``` mermaid
flowchart TD
    subgraph React["React"]
        direction TB
        R1["Компонент / форма"] --> R2["функція з contract.ts"]
        R2 --> R3["HTTP-запит до API"]
        R3 --> R4["відповідь API"]
        R4 --> R5["локальний стан компонента (useState)"]
        R5 --> R6["оновлений інтерфейс"]
    end

    subgraph Angular["Angular"]
        direction TB
        A1["Компонент / форма"] --> A2["FitnessApiService"]
        A2 --> A3["HttpClient"]
        A3 --> A4["HTTP-запит до API"]
        A4 --> A5["відповідь API"]
        A5 --> A6["Signals компонента"]
        A6 --> A7["оновлений інтерфейс"]
    end
```
