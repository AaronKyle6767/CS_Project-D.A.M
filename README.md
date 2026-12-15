# CS 2 Yearlong Project
> Team D.A.M. 🤤🤤🤤

This repository serves as the central data storage and documentation hub for Team D.A.M.'s CS2 Yearlong Project: **Operation: Save Your Goldfih**.

## About Project
A console-based Python tycoon game and financial dashboard where players have 30 days (with 10 actions per day) to buy and cgrow businesses, manage loans and debt, and raise 100 trillion dollars to rescue their cutie patootie goldfih.

## Team Members
- John Owen Depidep
- Aaron Kyle Agramos
- Arden Cristino Mercado II

> **Disclaimer:** Everything here is tentative; minor changes might be made if the situation requires. - J.O.  
> Stuff r gonna change if some things are too difficult to achieve (for us or to the player). - A.A.

# ANNEX F – Project Proposal

**COMPUTER SCIENCE 2 – Yearlong Programming Project**
- **Grade and Section:** 8-Adelfa
- **Group Number:** 67
- **Date of Submission:** 12/15/2026
- **Project Team Members:** John Owen Depidep, Arden Cristino Mercado II, Aaron Kyle Agramos

---

## I. Project Title
**Operation: Save Your Goldfish - The Business & Debt Tycoon Analyzer**

## II. Brief Project Description
Operation: Save Your Goldfish - The Business & Debt Tycoon Analyzer is a console-based Python tycoon game and financial data insights dashboard (with an OPTIONAL Streamlit GUI upgrade in later quarters) designed for people in general studying business and debt management. On Day 1, the mafia steals the player's goldfish and demands a $100 trillion cash ransom to be paid within 30 days. Each day provides a 10 / 10 Action Bar for moves in the game (taking capped loans, buying or upgrading with business tiers, selling assets for liquidity, and repaying compounding debt) while checking the built-in analyzer will cost zero action points. Every action is logged inside JSON save files. If the players reach the $100 trillion in cash with NO debt, it unlocks the final choice: either Pay the Ransom (reduces cash by $100T and triggers a super sugoi anime girl transformation cutscene) or Keep the money (keeps the $100T and player becomes a greedy monopoly). If they run out of time or go bankrupt, the program outputs a post-game financial autopsy report.

## III. Problem Statement
Students and people in general often find business finance and debt management (like cash flow, asset liquidity, exponential scaling, and compounding loan interest) boring in static spreadsheets and in other plain forms. Without clear guidance, it is hard for people to see how, for example, borrowing accelerates growth while risking debt traps and bankruptcy. This application addresses that gap by turning that same business and debt tracking into a fun, humorous tycoon game with a structured data analyzer, enabling players to manage multiple save files (to try different strategies and endings), inspect transaction files, compute daily statistics, and visualize net worth vs. debt trends over time.

## IV. Project Objectives
At the end of the project, the application should be able to:
- Implement full CRUD (Create, Read, Update, Delete) operations on multiple game save files and player budget notes persistently using JSON.
- Automatically log all gameplay transactions (business purchases, sales, daily revenue, loans, daily interest, and repayments) into each save file's read-only log while also enforcing strict input validations and supporting Search, Filter, and Sort operations.
- Deliver balanced tycoon and debt mechanics including a 10/10 daily Action Bar, different business sizes, asset liquidation (selling businesses at ~75% value), a Net Worth-based loan cap, 5-day mafia interest check-in penalties, early bankruptcy detection (so when the player is bankrupt they don't have to wait), and three endings (Love/Gold Fish GF, Greed/Monopoly, and Financial Autopsy).
- Compute daily descriptive statistics (mean, median, highest, lowest earning days, and range, with empty-list checks to prevent errors) alongside data insights (debt-to-income ratio, total money taken by interest, and `matplotlib` for net worth vs. debt trend charts).
- Maintain clean, modular Python code by using modular functions organized inside `main.py` (with optional `storage.py`, `game_engine.py`, `analyzer.py`, etc. if taught) with error handling, testing for edge cases and economy balance, and organized GitHub documentation (all data fictional for data privacy).

## V. Proposed Application Features

| Proposed Feature | Description | Expected Output |
| :--- | :--- | :--- |
| **Create Record** | Creates a new game save file, adds a custom player budget note, or logs a gameplay transaction (buy/sell business, revenue, loan, interest, repayment) with input validation. | New save slot, budget note, or transaction record appended with unique incremental ID. |
| **Read / Display Records** | Displays all available save slots, budget notes, or active save's transaction ledger in a formatted console table. | Formatted table with readable money formatting (example: $1.5T, $500K). |
| **Update Record** | Renames/updates save file metadata or edits player budget notes (locked gameplay transactions remain read-only to prevent cheating). | Updates save slot or budget note saved to JSON. |
| **Delete Record** | Deletes an unwanted save file or custom budget note by ID after user confirmation. | Selected save file or budget note removed. |
| **Search Record** | Searches the active transaction ledger by Record ID, Day, or business/lender name. | Matching transaction rows displayed to user. |
| **Sort / Filter Records** | Filters transactions by category (Revenue, Expense, Loan Taken, Interest, Debt Payment) or day, and sorts by amount (ascending/descending). | Filtered or sorted transaction list. |
| **Generate Statistics** | Groups transactions by day and computes total revenue, expenses, remaining debt, cash, net worth, daily mean, median, min, max, and range. | Statistical summary printed to the console (handles empty days properly). |
| **Generate Reports** | Produces a financial insights report (debt-to-income ratio, total money gone from interest, and percent progress to $100T) and a `matplotlib` Net Worth vs. Debt chart. | Text insights report and saved/displayed PNG chart. |
| **Save and Load Data** | Automatically loads and saves game state (day, actions, cash, debt, businesses, `next_id`, notes, transactions) to JSON files in `saves/`. | Persistent JSON save files are preserved across sessions without errors. |
| **Other Features** | 10/10 daily Action Bar, 5-day mafia interest penalty, early bankruptcy check, random daily events, and 3 endings (Love/Fih GF, Greed/Monopoly, Autopsy). Interest compounds once per day at the end of the day (after the player's 10/10 actions). There are 2 sources where the player can get a loan: The City Bank (5%/day, has no check-in penalty) and the Mafia Loan Sharks (15%/day), which checks every 5th day if the player made a payment and adds a 20% penalty fee to the remaining mafia debt if the player didn't pay anything during the 5-day window. | Balanced 30-day progression, clear interest and penalty updates, and different final ending scenes. |

> **Note:** Full CRUD applies to Save Slots and Budget Notes ONLY. Transaction records are read-only after being created to stop cheating.

## VI. Data Requirements

| Data Field | Data Type | Description | Sample Value |
| :--- | :--- | :--- | :--- |
| `record_id` | `int` | Unique incremental ID (via `next_id` counter) | `1001` |
| `day` | `int` | In-game simulation day (1–30) | `17` |
| `category` | `str` | Revenue, Expense, Loan Taken, Interest, Debt payment | `"Loan Taken"` |
| `source_name` | `str` | Business tier / loan lender name | `"Mafia Loan Shark"` |
| `amount` | `int` | Amount of Dollars | `67` |
| `interest_rate` | `float` | Daily interest rate applied to debt (0.0 for non-loans) | `0.15` |

- **Source of Data:** Player gameplay, budget notes, and in-game generated daily revenue, interest, and event outcomes.
- **Proposed Data Storage Format:** JSON (`data/transactions_example.json` for the sample data set, `saves/slot_X.json` for game save files). Each save file is a JSON file holding `save_name`, `day`, `actions_left`, `cash`, `current_debt`, `next_id`, `businesses`, `notes`, and `transactions` (a list of transaction dictionaries) with all money values stored as integers (`int`) for ease of use. `businesses` stores each owned tier as `{"count": int, "unit_value": int, "daily_income": int}`.
- **Sample Data Record** *(also saved in `data/transactions_example.json` in repo)*:

```json
{
  "save_name": "Run 1",
  "day": 1,
  "actions_left": 10,
  "cash": 10000,
  "current_debt": 10000,
  "next_id": 1002,
  "businesses": {},
  "notes": [],
  "transactions": [
    {
      "record_id": 1001,
      "day": 1,
      "category": "Loan Taken",
      "source_name": "Mafia Loan Shark",
      "amount": 10000,
      "interest_rate": 0.15
    }
  ]
}
```

- **Data Privacy Considerations:** All data is FICTIONAL and SIMULATION-BASED; there is no real personal, banking, or confidential user information being collected or stored.

## VII. Integration of Programming Concepts

| Programming Concept | Proposed Application |
| :--- | :--- |
| **Functions and Arguments** | Modular functions organized inside `main.py` (with option to do `storage.py`, `analyzer.py`, etc. in future quarters if taught) such as `create_save()`, `backup_save()`, `log_transaction()`, `get_valid_int()`, `format_money()`, `compute_daily_stats()`, and `trigger_ending()` *(Tentative Function Names)*. |
| **Iterative Control Structures** | `while` loops for the main menu, 10/10 daily action bar, and 30-day game loop; `for` loops for transaction lists, grouping profits per day, and applying daily profits. |
| **Arrays / Python Lists** | Storing save file transaction records and budget notes as Python lists of dictionaries for searching, filtering, sorting, and statistical analysis. |
| **Programming Libraries** | `json` for save files, `statistics` for daily mean/median/range, `random` for daily events, and `matplotlib` for Net Worth vs. Debt charts (with optional `streamlit` UI later). |
| **Conditional Statements** | Input validation, loan cap checks, 5-day mafia penalty checks, early bankruptcy detection, empty-list statistics checking, and going between the Love, Greed, and Lose endings. |
| **File Handling / JSON** | Reading from and writing to JSON save files with `.get()`, error handling for missing/empty files, and backups in `backups/`. |

## VIII. Application Wireframe
File too big to attach here. File is attached in repository as `docs/wireframe.pdf`.

## IX. Expected Data Insights

| Expected Insight | Data Required | Proposed Analysis |
| :--- | :--- | :--- |
| **Net Worth, Liquidity & Ransom Progress** | `cash`, `current_debt`, `businesses`, `day` | Track on-hand cash vs. business asset value, remaining debt, and % progress toward $100T cash goal. `Net Worth = cash + sum(count * unit_value) - current_debt` |
| **Debt to income and interest burn** | `category`, `amount`, `interest_rate` | Compare total loan interest vs. total business revenue to evaluate cash losses. `Debt to income Ratio = current_debt / total_revenue`, `Money lost to interest = sum of interest transactions` |
| **Daily Cash Flow & Strategy Comparison** | `day`, `amount`, `save_name` | Group transactions by day to compute daily mean, median, best/worst day, and range where outcomes are compared across save slots. `Daily Mean = mean of Daily net profit (Revenue - Expenses grouped by day)` |

## X. Project Task Schedule

| Task / Activity | Assigned Member(s) | Target Date | Expected Output |
| :--- | :--- | :--- | :--- |
| Project Conceptualization | John Owen, Arden Cristino, Aaron Kyle | 12/8/26 | Finalized title (*Operation: Save Your Goldfish*), 30-day rules, 10/10 action bar, 3-ending story |
| Data Planning | John Owen | 12/12/26 | JSON save/transaction schematic, save/backup plan, and `data/transactions_example.json` |
| Application Design | John Owen (Assisted by Arden and Aaron) | 12/14/26 | Wireframes and program flowchart (`docs/wireframe.pdf`) |
| Proposal Development | John Owen, Arden Cristino, Aaron Kyle | 12/14/26 | Completed Annex F proposal (`docs/project_proposal.md`) |
| Repository Setup | Aaron Kyle | 12/8/26 | Organized GitHub repo with `README.md`, `data/`, and `docs/` |
| Program Development | All Members | Q3 | Working Python tycoon and analyzer app in `main.py` (with optional multi-file `.py` app) |
| Testing and Debugging | All Members | Q3 | Verified save files, backups, input validation, economy balancing, and 30-day loop |
| Documentation | All Members | Q3–Q4 | Updated docs and inline code comments |
| Final Presentation | All Members | Q4 | Live demo and presentation |

## XI. Project Repository
- **GitHub Repository Name:** `CS_Project-D.A.M`
- **GitHub Repository Link:** `https://github.com/AaronKyle6767/CS_Project-D.A.M`

## XII. References and Resources
- Viloria, P.M., Jr. *Computer Science 2 - Yearlong Programming Project: Data Insights Dashboard (Project Milestone 1 Details).*
- Python Software Foundation. *Python 3 Standard Library Documentation (`json`, `statistics`, `random`).* https://docs.python.org/3/library/
- Matplotlib Development Team. *Matplotlib: Visualization with Python (`matplotlib.pyplot`).* https://matplotlib.org/
- Streamlit Inc. *Streamlit Documentation (Optional Future UI reference).* https://docs.streamlit.io/
- Khan Academy. *What is interest and how does it work? (Article).* https://www.khanacademy.org/college-careers-more/financial-literacy/xa6995ea67a8e9fdd:budgeting-and-saving/xa6995ea67a8e9fdd:saving-money/a/what-is-interest-and-how-does-it-work
- Investopedia. *Debt-to-Income (DTI) Ratio.* https://www.investopedia.com/terms/d/dti.asp
- MongoDB. *What IS JSON?.* https://www.mongodb.com/resources/languages/what-is-json

## XIII. Teacher’s Comments and Recommendations
Project Status:
- [ ] Approved
- [ ] Approved with Minor Revisions
- [ ] For Major Revision
- [ ] For Resubmission

Teacher’s Signature: ______________________ Date: __________________

Written in Docs, Converted using online ai converter and manual edits.
