# UI/UX Internship Project Submission - Codec Technologies

This repository contains the comprehensive system design documentation, user persona mapping, and structural information architectures for two selected dashboard projects.

---

## Project 1: Digital Banking Super Dashboard (FinTech)

### 1. Problem Statement & Objective
Design a comprehensive FinTech dashboard that unifies personal capital tracking, payments, and card management into a simplified user experience. The primary challenge is balancing data-heavy financial information with security and a clean, non-intimidating visual flow for daily users.

### 2. Core User Personas
* **The Daily Spender:** Needs immediate access to current balance, quick funds transfer, and immediate transaction confirmation.
* **The Budget Tracker:** Needs clear visual breakdowns of monthly expenditures without navigating deep into settings menus.

### 3. Information Architecture (The App Map)
* **Dashboard (Home):** Total Balance | Quick Actions (Send, Scan QR, Pay Bills) | Recent Transactions List | Expense Donut Chart.
* **Cards Management:** Visual representation of Debit/Credit Cards | Toggle to freeze/unfreeze card | Spending limits slider.
* **Payments & Transfers:** Beneficiary list | Amount input field | Secure PIN confirmation state.

### 4. Wireframe Layout & Component Design
* **Header:** Search bar, Notification icon (bell), Profile avatar.
* **Main Section (Left 2/3):** 
  * A prominent container box displaying the account holder's balance with a "Quick Transfer" row underneath featuring recent contact shortcuts.
  * A neat table listing the 5 most recent transactions with clear icons indicating category (Food, Utilities, Salary) and color-coded amounts (Green for credit, Red for debit).
* **Sidebar Section (Right 1/3):** 
  * A visual debit card element with a quick toggle button labeled "Block Card."
  * A circular donut chart dividing monthly spending into categories (Shopping: 40%, Food: 30%, Bills: 30%).

---

  ## Project 2: Smart Home IoT Control System (IoT / Consumer Tech)

### 1. Problem Statement & Objective
Design a centralized control center for residential smart devices. The primary objective is to display real-time machine/device states across various rooms and enable instant automation adjustments while maintaining visual consistency.

### 2. Core User Personas
* **The Tech-Savvy Resident:** Wants to build automated routines (e.g., "Good Night" mode that shuts off all appliances) with minimal clicks.
* **The Casual User:** Needs a direct, highly readable toggle interface to turn appliances on or off without lag confusion.

### 3. Information Architecture (The App Map)
* **Main Hub:** General home status (Overall energy usage, active devices count) | Room quick-filters (Living Room, Bedroom, Kitchen) | Global Routines triggers.
* **Device Control Panels:** Dedicated grid cards with state indicators (On/Off switches, Brightness percentages, Climate control dials).

### 4. Wireframe Layout & Component Design
* **Top Banner:** Quick greeting, local weather, and a summary block stating: "3 Devices Active | Energy consumption normal."
* **Room Selector Tabs:** A horizontal scroll tracking menu bar allowing users to switch between rooms seamlessly.
* **Grid Dashboard:** A clean multi-column grid layout consisting of rectangular device tiles:
  * **Smart Bulb Tile:** Displays an active icon, current brightness percentage (e.g., "75%"), and a simple toggle switch component.
  * **Air Conditioner Tile:** Displays ambient temperature, a modern circular dial interface to tweak the target climate, and mode options (Cool, Fan, Eco).
  * **Security Camera Card:** A larger card featuring a live simulated video feed box with a binary status pill labeled "Live/Monitoring."
