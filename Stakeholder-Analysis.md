# 👥 Stakeholder Analysis: Farmers_Market_Bot

| Stakeholder | Power (H/L) | Interest (H/L) | Role/Engagement |
| :--- | :--- | :--- | :--- |
| SME Owner (Agri-Trade) | High | High | Primary Sponsor: Approves price logic and business rules. |
| End Users (Farmers) | Low | High | Target Audience: Rely on the bot for daily market price transparency. |
| Course Instructor | High | Low | Auditor: Evaluates technical quality, documentation, and Git flow. |
| Immortal Digital Team | High | High | Developers: Responsible for project success and technical execution. |
| Telegram API | High | Low | External Dependency: Platform provider for service uptime and API limits. |
| Data Sources (CRF/MoC) | Medium | Low | Information Providers: Websites used for automated web scraping. |

---

## 🎯 Management Strategy

### 🟢 High Power / High Interest (Manage Closely)
* SME Owner: Conduct bi-weekly demo sessions to show progress. Ensure the "Daily Broadcast" aligns with their business timing (7:00 AM).
* Immortal Digital Team: Maintain daily internal communication. Use the GitHub Project Board to track tasks and prevent bottlenecks.

### 🟡 High Power / Low Interest (Keep Satisfied)
* Course Instructor: Keep the GitHub Wiki and README updated. Follow a strict "Feature Branch" workflow to demonstrate professional version control.
* Telegram API: Monitor API updates and rate limits. Implement error handling to ensure the bot restarts automatically if the connection drops.

### 🔵 Low Power / High Interest (Keep Informed)
* End Users (Farmers): Prioritize UI/UX simplicity. Use clear Khmer language and large, easy-to-tap buttons. Collect feedback during the testing phase to refine response speed.

### ⚪️ Low Power / Low Interest (Monitor Only)
* Data Sources: Regularly check if target websites (e.g., Cambodia Rice Federation) have changed their HTML structure, as this could break the automated scraper.

---
> **Document Owner :* REAM Rithy  & SOK SOVANRITH *