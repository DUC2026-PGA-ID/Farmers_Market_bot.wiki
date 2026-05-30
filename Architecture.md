
<img width="1063" height="579" alt="photo_2026-05-30_15-14-54" src="https://github.com/user-attachments/assets/dc65be8d-2d12-4ea1-b3ce-db3d521c08de" />
# Database Architecture & Design

## 1. Physical Entity-Relationship Diagram
```erDiagram
%%{init: { "layout": "elk" } }%%
    users {
        INT user_id PK
        VARCHAR(50) username
        VARCHAR(100) full_name
        VARCHAR(20) phone_number UK
        DATETIME created_at
    }
    crops {
        INT crop_id PK
        VARCHAR(100) crop_name
        VARCHAR(50) category
        VARCHAR(20) unit
    }
    markets {
        INT market_id PK
        VARCHAR(100) market_name
        VARCHAR(50) province
        VARCHAR(50) district
        DECIMAL(10,6) latitude
        DECIMAL(10,6) longitude
    }
    buyers {
        INT buyer_id PK
        VARCHAR(100) company_name
        VARCHAR(100) contact_person
        VARCHAR(20) phone UK
        VARCHAR(100) location
    }
    alerts {
        INT alert_id PK
        INT user_id FK
        INT crop_id FK
        DECIMAL(10,2) target_price
        ENUM('below','above') alert_type
        BOOLEAN is_active
    }
    price_records {
        INT price_id PK
        INT crop_id FK
        INT market_id FK
        DECIMAL(10,2) price_per_unit
        DATE record_date
        VARCHAR(100) source
    }
    weather_logs {
        INT weather_id PK
        INT market_id FK
        DATE forecast_date
        VARCHAR(50) condition
        ENUM('none','low','medium','high') warning_level
    }
    transactions {
        INT transaction_id PK
        INT buyer_id FK
    }
    users ||--o{ alerts : "creates"
    crops ||--o{ alerts : "tracks"
    crops ||--o{ price_records : "has"
    markets ||--o{ price_records : "records"
    markets ||--o{ weather_logs : "monitors"
    buyers ||--o{ transactions : "makes"