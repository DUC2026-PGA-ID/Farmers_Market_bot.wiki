# 📜 Project Charter: Farmers_Market_Bot 

## 1. Problem Statement
Farmers in provincial areas (such as Kampot and Battambang) suffer from a lack of transparency regarding current agricultural market prices in Phnom Penh. This information gap allows middlemen to pressure farmers into selling their crops at lower-than-market rates.

Why a Telegram Bot instead of a Website or App?
* Accessibility: Most farmers already use Telegram for daily communication; they don't need to learn a new interface or download a heavy app.
* Low Data Usage: Telegram operates efficiently even in areas with weak or limited internet connectivity.
* Instant Alerts: Push notifications ensure farmers receive the most critical information—the daily price—the moment it is updated.

---

## 2. Project Objectives (SMART)
* Specific: Develop a Telegram Bot that automatically scrapes daily rice and pepper prices from Phnom Penh and broadcasts them to registered farmers every morning.
* Measurable: The bot must handle a minimum of 100 concurrent users and respond to manual price inquiries in under 3 seconds.
* Achievable: The Immortal Digital team will utilize Python and MySQL to build the core logic within the remaining 7 weeks of the course.
* Relevant: This solution directly addresses the "price unfairness" issue for farmers, aligning with the SME's goal of improving the agricultural supply chain.
* Time-bound: Completion of development, testing, and final deployment by Week 12.

---

## 3. Scope Boundaries

### ✅ In-Scope (Features we WILL build)
* User Registration: Automatically register farmers when they click /start (saving Chat IDs in MySQL).
* Automated Daily Broadcast: A background script to fetch prices (Auto-Scraping) and push market rates to all users every morning.
* On-Demand Price Inquiry: Custom Khmer keyboard buttons for instant price checks (Rice and Pepper).
* Market Trends: Provide short, automated text summaries indicating whether prices are trending up or down.

### ❌ Out-of-Scope (Features we will NOT build)
* E-commerce/Trading: No direct buying, selling, or payment processing within the bot.
* Multi-language Support: The bot will support the Khmer language only for the initial version.
* Direct Farmer-to-Exporter Chat: No direct messaging feature between farmers and buyers.

---

## 4. Technical Constraints
* Budget: $0.00. The project will be developed using entirely free resources, including the free Telegram Bot API, open-source Python libraries, and free-tier hosting/database services.
* Platform: Developed using the Telegram Bot API (Python library: pyTelegramBotAPI).
* Database: MySQL for persistent storage of user data and historical price logs.
* Automation: Use of Python schedule or cron jobs for managing the timing of automated broadcasts.

---
> Document Owner: SOK SOVANRITH &  HENG MINOU