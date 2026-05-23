# Software Requirements Specification (SRS)

**Project Name:** Agri-Trade Platform  
**Date:** May 23, 2026  
**Document Version:** v1.0  

---

## 1. Target User Personas
This section defines the core user groups identified during the discovery phase.

### 1.1 Persona: Seller (Agricultural Producer)
* **Description:** Farmers and agricultural traders who use the platform to monitor daily market prices, list their harvest for bulk or retail sale, and connect securely with verified buyers.
* **Key Attributes:** Highly price-sensitive, time-constrained during harvest, reliant on mobile phones, vulnerable to middlemen manipulation.

**Interview Cohort:**

* **SOK SOVANRITH (Corn Crop):** > "As a farmer, the problems that I face at home are the weather problems, the lack of water sources, the problem of soil infertile and the lack of technical problems in agriculture and cultivation during rice farming, and the problems related to prices and the problems in exporting domestically and internationally. And the solution I want is that I want a solution that can track time as well as weather changes and the price of increasing and decreasing daily. Another is to know the price of selling and retailing so that we farmers can easily track and save a lot of time."

* **REAM RITHY (Chili Crops):** > "As a farmer who relies on agriculture to grow chili for a living, I want an app that can solve the problem of price, know the daily price of chili, and know merchants who can buy agricultural products from us regularly because chilies cannot be stored for long. Therefore, if we do not sell them quickly and in time, they may spoil, which will waste our time and money."

* **ROEUNG BUNHENG (Watermelon Crop):** > "As a farmer with a watermelon farm, the difficulties I face every day are related to the general market price of watermelons and contacting middlemen to buy my watermelons. On the hand, it is related to the time spent in selling, which makes my sales slow. Therefore, if there is any program that helps facilitate my sales, it would be great. What I need is, first, the daily price of watermelons, second, the contact number of middlemen who can come to buy my watermelons at the farm, and third, the price of watermelons, whether the price of watermelons decreases or increases each day. If there is such a program, it would be really good to facilitate my work."

* **HENG MINOU (Rice Trader):** > "The problem I face every day is the difficulty of knowing the actual market price of rice. Sometimes, I am unsure what price I should sell at, and I end up selling cheaper than the market rate without even realizing it. Finding daily rice price information is not easy, as there is no clear and reliable source of information. Every day, I have to ask around for updates from other people, or contact mills and rice purchasing locations one by one to inquire about prices. However, the prices I get from different places are not the same, and often I cannot tell which one reflects the true market value. Additionally, I want to know rice prices across different provinces and regions, because some places buy at higher prices than others. But gathering this kind of information takes a lot of time, and it is hard to get in touch with the right people. Another important issue is that I need clear details about buyers or rice mills such as their business names, phone numbers, and exact locations so I can contact them easily and avoid being cheated or misled about prices. Sometimes, there are middlemen who lower the price or provide false information, which causes farmers and rice sellers to lose money. In particular, most farmers and rice traders are older people who are not very familiar with technology or searching for information online. As a result, they mostly rely on information from others, which is often unclear or outdated. I believe that if there were an application that could display clear, regularly updated daily rice prices, it would be a huge help. This app should be able to show prices by province and by individual rice mill, and also include clear information about buyers such as their phone numbers, locations, and the prices they are currently offering. Furthermore, it would be even more convenient for farmers and traders if the app could send notifications when rice prices rise or fall, and if it were easy to use on mobile phones and available in the Khmer language."

* **SENG KOEMNAN (Mango Farmer):** > "I am a mango farmer. Every year, I have an abundant harvest, but the main difficulty I face is not knowing where to sell or who to contact to buy my produce when I have a large yield. Furthermore, because I have a large quantity of mangoes, I have to spend time contacting buyers and figuring out transportation to deliver the mangoes to them. This consumes a lot of my time and also requires me to spend my own personal money. If I had an App or a Telegram Bot, it would really help ease my burden. First, I want a feature to track market prices. Second, regarding buyers, I want to have access to many buyers so I can contact them to compare prices and see who offers the best rate for buying my entire harvest in bulk. This would make it easier to decide who to contact and sell to. Additionally, I want a feature for retail sales. Since I have a lot of crops, some are of high quality and some are lower quality. I want a place to retail the lower-quality (B-grade) mangoes to people who want to buy them, so I can still make some profit instead of just throwing them away. Another issue is transportation. If I contact a buyer and they require me to transport the produce to their location, it is very difficult due to geography. If we are far apart and I don't know their exact location, it's hard. Therefore, I need a Map feature to make it easy for me to travel to them, or for them to easily navigate and come pick up the crops from my farm. Lastly, regarding phone numbers and identities: I want all buyers on the platform to have registered phone numbers and clear identification. This will prevent me from being scammed or deceived by anonymous buyers and will give me much more confidence in using the application. In conclusion, if an app like this existed, it would make my life so much easier, cut down my expenses, and save me a lot of time. If this really existed, it would be incredibly good."

---

## 2. User Interview Insights & Pain Points
Derived from raw interview data collected on May 23, 2026.

### 2.1 Seller Insights
* **User A (Ream Rithy):** *"If we do not sell them quickly and in time, they may spoil, which will waste our time and money."* ➔ **Pain Point:** Extreme time sensitivity and spoilage risk due to lack of immediate buyers.
* **User B (Heng Minou):** *"Sometimes, there are middlemen who lower the price or provide false information, which causes farmers and rice sellers to lose money."* ➔ **Pain Point:** Vulnerability to price manipulation and opaque market rates.
* **User C (Roeung Bunheng):** *"Contact the number of middlemen who can come to buy my watermelons at the farm."* ➔ **Pain Point:** Logistical struggles; needs buyers to handle direct farm pickup.
* **User D (Seng Koemnan):** *"I want all buyers on the platform to have registered phone numbers and clear identification. This will prevent me from being scammed."* ➔ **Pain Point:** Lack of trust and high fear of being scammed by anonymous buyers.
* **User E (Sok Sovanrith):** *"I want a solution that can track time as well as weather changes..."* ➔ **Pain Point:** Severe impact of unpredictable weather on harvesting schedules.

---

## 3. Functional Feature Summary
This section translates user needs into high-level features, structured by user role.

### 3.2 Seller Features

| Feature ID | Feature Name | Description | Priority |
| :--- | :--- | :--- | :--- |
| **REQ-S01** | Daily Price Tracker | As a Seller, I want to view verified daily market prices and trends so that I can avoid being cheated by middlemen. | High |
| **REQ-S02** | Verified Buyer Directory | As a Seller, I want to browse a directory of verified buyers with contact info so that I can safely sell without fear of scams. | High |
| **REQ-S03** | Push Notifications | As a Seller, I want to receive instant alerts for price changes so that I can sell at the most profitable time. | High |
| **REQ-S04** | Map Integration | As a Seller, I want to share my farm's exact location so that buyers can easily navigate to me for crop pickup. | Medium |
| **REQ-S05** | B-Grade Retail Market | As a Seller, I want to list lower-quality crops for retail sale so that I can recover costs and prevent food waste. | Medium |
| **REQ-S06** | Weather Alerts | As a Seller, I want to check local weather forecasts so that I can plan my harvesting safely. | Low |

---

## 4. Next Steps & Traceability
* [ ] Map features to technical sprint tasks.
* [ ] Create UI/UX wireframes for high-priority features (REQ-B01, REQ-S01).
* [ ] Validate requirements layout with engineering team.