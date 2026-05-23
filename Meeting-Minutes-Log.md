# Meeting Minutes Log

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