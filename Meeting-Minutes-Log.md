# Meeting Minutes Log

# Meeting Minutes Log
## Week 8: [05/30/2026] Milestone Deliverables & Compliance Review

* **Attending:** [SOK SOVANRITH], [HENG MINOU], [SENG KOEMNAN], [REAM RITHY], [ROEUNG Bunheng]
* **Status:** Phase 2 – Week 8 Technical Checkpoint Preparation

---

### Decisions Made
* Agreed to complete **GitHub Wiki - Architecture Page Update**: create a publication‑grade *Physical Entity‑Relationship Diagram* detailing **all tables, matching data types, exact primary/foreign keys, and specific relationship lines**, and embed it into the Architecture page as the official system design reference.
* Agreed to implement **Repository DDL Script Verification**: develop a database schema creation script named `schema.sql`, store it strictly inside the `src/models/` repository path, and use it exclusively for database setup — **no manual or untracked GUI database creation is permitted**; all structure must be defined in version‑controlled code.
* Agreed to deliver **Live Command Integration Demo**: build and test a `/view_catalog` bot command that **dynamically pulls live rows from the product table** and renders the data clearly inside the Telegram interface as an updated custom menu, proving real‑time database integration works end‑to‑end.
* Agreed to perform **Agile Progress Verification**: fully update the GitHub Project Board with Sprint 3 columns (`To Do` / `In Progress` / `Done`), create cards for every database and development task, assign each card to the responsible developer, and **link each operational task directly back to verified developer assignments and commits** for full traceability.
* Confirmed all deliverables must be published to GitHub Organization assets before the end of the lab session to meet checkpoint requirements.

---

### Action Items
* **[SENG KOEMNAN]:** Lead **Architecture Page Update**: design the final Physical ERD covering all tables and relationships; ensure all data types and keys match the specification; upload the diagram to the Wiki and format the page to publication standard.  
  *Next Steps:* Finalize diagram and publish to Architecture Wiki page.

* **[SENG KOEMNAN]:** Lead **DDL Script Delivery**: write the full `schema.sql` creation script including all tables, constraints, indexes, and sample data; save at `src/models/schema.sql`, commit and push to the repository.  
  *Next Steps:* Verify script runs successfully and is correctly committed.

* **[SENG KOEMNAN]:** Lead **Live Command Implementation**: develop `/view_catalog` to connect to the database, fetch live records dynamically, and render them neatly in Telegram; test thoroughly to demonstrate dynamic domain reads.  
  *Next Steps:* Prepare command for instructor demo.

* **[HENG MINOU]:** Lead **Agile Board Management**: create Sprint 3 columns; add cards for *Architecture Update*, *Schema Creation*, *Command Development*, and *Verification*; assign each card to the correct member and link tasks to related commits/work.  
  *Next Steps:* Ensure all cards are in correct column and assignments are visible.

* **[SOK SOVANRITH]:** Review **ERD and schema.sql** for technical accuracy; confirm relationships, data types, and constraints are correctly defined and aligned with requirements.  
  *Next Steps:* Sign off on design correctness.

* **[REAM RITHY]:** Test **database initialization flow** using only the script — confirm no manual setup is required; validate `/view_catalog` correctly reflects live changes in the database.  
  *Next Steps:* Report integration test results.

* **[ROEUNG BUNHENG]:** Verify **traceability**: check every operational database task links back to a verified developer and repository history; ensure all deliverables are published in Organization assets.  
  *Next Steps:* Confirm all compliance rules are met.



## Week 7: [05/23/2026] User Story Map
* **Attending:** [SOK SOVANRITH], [HENG MINOU], [SENG KOEMNAN], [REAM RITHY], [ROEUNG Bunheng]
* **Status:** Phase 2 Audit
**Decisions Made:**
* Decided to implement **Daily Price and Weather Tracking** to help farmers monitor market fluctuations and plan harvests.
* Decided to develop a **Fast Buyer-Matching System** to help farmers sell crops quickly and prevent spoilage.
* Decided to build a **Verified Buyer Directory** with contact details and **Farm-Pickup Logistics** to prevent scams and facilitate direct sales.
* Decided to add a **Province-Level Price Comparison** tool with **Push Notifications** to ensure transparent market rates for traders.
* Decided to integrate **Map Navigation** for transport routing and a **B-Grade Retail Option** to reduce crop waste.

**Action Items:**
* **[SENG KOEMNAN]:** Conducted interviews and documented requirements for the **Mango Farmer** persona, identifying needs for Map integration, a B-grade retail option, and verified buyer identities to prevent scams. *Next Steps:* Finish the Wiki setup, Kanban Board, and README.md.
* **[HENG MINOU]:** Conducted interviews and documented requirements for the **Rice Trader** persona, focusing on province-level price comparisons, push notifications, and verified buyer information. *Next Steps:* Set up the Home-Wiki and collaborate with Sovanrith to finalize the Project Charter-Wiki.
* **[SOK SOVANRITH]:** Conducted interviews and documented requirements for the **Corn Crop** persona, focusing on weather tracking and daily price fluctuation monitoring. *Next Steps:* Draft the Project Charter-Wiki.
* **[REAM RITHY]:** Conducted interviews and documented requirements for the **Chili Crop** persona, focusing on the need for rapid buyer-matching to prevent crop spoilage. *Next Steps:* Draft the Stakeholder Analysis-Wiki.
* **[ROEUNG BUNHENG]:** Conducted interviews and documented requirements for the **Watermelon Crop** persona, highlighting the need for middlemen contact details and direct farm pickups.


## Week 6: [05/16/2026] - Project Realignment
* **Attending:** [SOK SOVANRITH], [HENG MINOU], [SENG KOEMNAN], [REAM RITHY], [ROEUNG Bunheng]
* **Status:** Phase 2 Audit

* **Decisions Made:**
1. **Scenario Selection:** Officially selected the "Agri-Trade" Farmers Market Bot mockup.
2. **Tech Stack:** Selected **Python** as the core backend language.
3. **Database:** Chosen **MySQL** to store user data (Chat IDs) and market price history.
4. **Sprint Focus:** **User Management** (handling and distinguishing between new vs. returning users when they press `/start`).
5. **Hosting & Deployment:** Selected **Render** as the free cloud platform to host the bot and ensure 24/7 uptime on a $0 budget.

* **Action Items: (Sprint Planning)**

## 👑 SENG KOEMNAN (Project Manager)
**Goal:** Organize the team and document the sprint.
* [ ] **Sprint 1 Backlog:** Go to the GitHub Kanban Board and move at least 3 technical tasks from "Backlog" to "To-Do".
* [ ] **Meeting Minutes:** Create the `Meeting Minutes Log` page in the GitHub Wiki and publish the Sprint Planning results.
* [ ] **Coordination:** Track the progress of the First Functional PR and ensure it is merged before the deadline.

## 💻 ROEUNG Bunheng (Lead Developer)
**Goal:** Build the core bot command.
* [ ] **Code /start Command:** Write the Python script (`bot.py`) to handle the `/start` command, including the welcome message and custom keyboard buttons.
* [ ] **Push to Branch:** Push the code to a new feature branch (e.g., `feature/start-command`) in the repository.
* [ ] **First Functional PR:** Create a Pull Request (PR) on GitHub. *(Do not merge it yourself; assign it to QA for review).*

## 🗄️ SOK SOVANRITH (Database Architect)
**Goal:** Design the database to handle User Management.
* [ ] **Database Schema:** Design the `users` table to track farmers (`id`, `chat_id`, `first_name`, `username`, `gender`, `province`, `onboarding_completed`, `onboarding_step`, `joined_date`).
* [ ] **Wiki Documentation:** Create a `Database Schema` page in the GitHub Wiki and document the table structure.
* [ ] **Collaboration:** Assist Technical Support in writing the Stakeholder Analysis in the Wiki.

## 🕵️‍♀️ HENG MINOU (QA / Tester)
**Goal:** Quality control and documentation formatting.
* [ ] **Home Wiki:** Finalize and format the main `Home` page in the GitHub Wiki.
* [ ] **Review & Merge PR:** Review the Lead Developer's Pull Request for the `/start` command, test the code, and click "Merge pull request" on GitHub.
* [ ] **Collaboration:** Assist the Database Architect in verifying the user data types for the Database Schema.

## ⚙️ REAM Rithy (Technical Support)
**Goal:** Prepare the server and hosting environment.
* [ ] **Server Setup:** Create a free account on **Render** for the team's $0 budget deployment.
* [ ] **Research:** Research the steps required to run a Python Telegram Bot 24/7 on **Render** using webhooks or continuous tasks.
* [ ] **Stakeholder Analysis:** Write and publish the `Stakeholder Analysis` page in the GitHub Wiki (with help from the Database Architect).

to link the first 3 Issues to the Project Board.

## Week 5: [05/09/2026] - Project Realignment
* **Attending:** [SOK SOVANRITH], [HENG MINOU], [SENG KOEMNAN], [REAM RITHY]
* **Status:** Phase 2 Audit
* **Decisions Made:**
    1. Selected the [Farmers Market Bot] mockup.
    2. Reset the repository to remove leaked API keys.
    3. Finalized Node.js as the backend language.
* **Action Items:**
    * [SENG KOEMNAN] to finish the Wiki setup. Update kanban Board. Meeting Minutes Log-Wiki, Add description README.md .
    * [HENG MINOU] Home-wiki
    * [SOK SOVANRITH],[HENG MINOU] project Charter-wiki
    * [REAM RITHY],[SOK SOVANRITH] Stakeholder Analysis-Wiki
    
to link the first 3 Issues to the Project Board.

---
*(Add new entries at the top of this page every week)*