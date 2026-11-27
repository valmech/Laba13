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
        A4 --> A5["оновлений інтерфейс"]
    end
```
