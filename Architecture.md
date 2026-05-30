# Database Architecture & Design

## 1. Physical Entity-Relationship Diagram
<!-- ↓↓↓ YOUR IMAGE WILL APPEAR HERE ↓↓↓ -->

---

## 2. Table Definition Specification
| Table Name       | Column Name         | Data Type         | Constraints                          | Relationship / Description                                  |
|------------------|---------------------|-------------------|--------------------------------------|--------------------------------------------------------------|
| **users**        | `user_id`           | INT               | PK, AUTO_INCREMENT                   | Unique Telegram user ID — **1:N** to `alerts`               |
|                  | `username`          | VARCHAR(50)       | NULLABLE                             | Telegram username                                            |
|                  | `full_name`         | VARCHAR(100)      | NOT NULL                             | Seller/Buyer full name                                       |
|                  | `phone_number`      | VARCHAR(20)       | UNIQUE, NULLABLE                     | Verified contact number                                      |
|                  | `created_at`        | DATETIME          | DEFAULT CURRENT_TIMESTAMP            | Account creation timestamp                                   |
| **markets**      | `market_id`         | INT               | PK, AUTO_INCREMENT                   | Unique market ID — **1:N** to `price_records` & `weather_logs` |
|                  | `market_name`       | VARCHAR(100)      | NOT NULL                             | e.g., *Kampot Central Market*                                |
|                  | `province`          | VARCHAR(50)       | NOT NULL                             | Location: Kampot, Battambang                                |
|                  | `district`          | VARCHAR(50)       | NOT NULL                             | District name                                                |
|                  | `latitude`          | DECIMAL(10,6)     | NULLABLE                             | GPS coordinate (for Map Integration)                         |
|                  | `longitude`         | DECIMAL(10,6)     | NULLABLE                             | GPS coordinate                                               |
| **crops**        | `crop_id`           | INT               | PK, AUTO_INCREMENT                   | Product Catalog — **1:N** to `price_records` & `alerts`     |
|                  | `crop_name`         | VARCHAR(100)      | NOT NULL                             | e.g., *Rice, Corn, Mango*                                    |
|                  | `category`          | VARCHAR(50)       | NOT NULL                             | Grain / Fruit / Vegetable / B-Grade                          |
|                  | `unit`              | VARCHAR(20)       | NOT NULL                             | kg / sack / piece                                            |
| **price_records**| `price_id`          | INT               | PK, AUTO_INCREMENT                   | Daily Price Tracker data — linked to `crops` & `markets`     |
|                  | `crop_id`           | INT               | FK → crops.crop_id, NOT NULL         | Foreign Key: which crop                                      |
|                  | `market_id`         | INT               | FK → markets.market_id, NOT NULL     | Foreign Key: which market                                    |
|                  | `price_per_unit`    | DECIMAL(10,2)     | NOT NULL                             | Verified daily price                                         |
|                  | `record_date`       | DATE              | NOT NULL                             | Date price was logged                                        |
|                  | `source`            | VARCHAR(100)      | NULLABLE                             | Price verification source                                    |
| **alerts**       | `alert_id`          | INT               | PK, AUTO_INCREMENT                   | Push Notifications — linked to `users` & `crops`            |
|                  | `user_id`           | INT               | FK → users.user_id, NOT NULL         | Foreign Key: alert owner                                     |
|                  | `crop_id`           | INT               | FK → crops.crop_id, NOT NULL         | Foreign Key: crop to monitor                                 |
|                  | `target_price`      | DECIMAL(10,2)     | NOT NULL                             | Price threshold                                              |
|                  | `alert_type`        | ENUM('below','above') | NOT NULL                        | Trigger condition                                            |
|                  | `is_active`         | BOOLEAN           | DEFAULT TRUE                         | Alert status                                                 |
| **buyers**       | `buyer_id`          | INT               | PK, AUTO_INCREMENT                   | Verified Buyer Directory — **1:N** to `transactions`         |
|                  | `company_name`      | VARCHAR(100)      | NOT NULL                             | Buyer business name                                          |
|                  | `contact_person`    | VARCHAR(100)      | NOT NULL                             | Name of contact                                              |
|                  | `phone`             | VARCHAR(20)       | UNIQUE, NOT NULL                     | Verified contact                                             |
|                  | `location`          | VARCHAR(100)      | NOT NULL                             | Operating area                                               |
| **weather_logs** | `weather_id`        | INT               | PK, AUTO_INCREMENT                   | Weather Alerts — linked to `markets`                         |
|                  | `market_id`         | INT               | FK → markets.market_id, NOT NULL     | Area forecast applies to                                     |
|                  | `forecast_date`     | DATE              | NOT NULL                             | Date of forecast                                             |
|                  | `condition`         | VARCHAR(50)       | NOT NULL                             | Rain / Sunny / Storm / etc.                                  |
|                  | `warning_level`     | ENUM('none','low','medium','high') | NOT NULL | Risk level for harvesting                                    |
| **transactions** | `transaction_id`    | INT               | PK, AUTO_INCREMENT                   | Records sales — linked to `buyers`                           |
|                  | `buyer_id`          | INT               | FK → buyers.buyer_id, NOT NULL      | Foreign Key: which buyer                                     |

---

### Relationship Rules
- **1-to-Many**: 
  `users` → `alerts`; 
  `markets` → `price_records`, `weather_logs`; 
  `crops` → `price_records`, `alerts`; 
  `buyers` → `transactions`
- **Foreign Keys**: Configured with `ON UPDATE CASCADE` / `ON DELETE RESTRICT`


<img width="6616" height="3367" alt="Database Integration Model-2026-05-30-080748" src="https://github.com/user-attachments/assets/d3aa70b9-f385-40af-bd56-6c192fd8ff9f" />