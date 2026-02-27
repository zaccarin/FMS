Perfect 👍 — you’re absolutely right.

Below is a **short, clean README** that explains only the **logic** and **keeps the Mermaid diagram** to clearly represent how the system works.

You can paste this directly into GitHub.

---

# FMS Planning & Timestamp Logic

*(Google Sheets + Apps Script)*

## Overview

This system automates:

* Planned date calculations (working-hours aware)
* Lead-time based scheduling
* Delay measurement
* Automatic actual timestamp capture when status changes

The script separates **Planning Logic** from **Execution (Actual) Logic**, ensuring structured and reliable workflow tracking.

---

# Core Logic

## 1️⃣ Working Hours Logic

The system stores:

* Opening Hour
* Closing Hour
* Working Duration
* Real-time `NOW()` reference

All planned calculations respect:

* Working hour boundaries
* Workday rules
* Holiday exclusions (if configured)

---

## 2️⃣ Planned Date Calculation Logic

When calculating a planned timestamp:

* If TAT stays inside working hours → add time directly
* If TAT exceeds working hours → roll forward to next valid working day
* If below opening hour → adjust to opening time

This guarantees realistic operational scheduling.

---

## 3️⃣ Lead Time Logic

Used for milestone-based scheduling.

```
Planned = Base Date + Lead Time - Offset
```

This supports workflows like:

* Event before dispatch
* Deadline before delivery
* Processing before payment stage

---

## 4️⃣ Delay Logic

Delay is calculated as:

```
If Actual > Planned:
    Delay = Actual - Planned
Else:
    No Delay
```

Visual formatting highlights:

* On-time tasks
* Delayed tasks
* Pending tasks

---

# 5️⃣ Timestamp Automation Logic (Execution Layer)

When a user edits a **Status column**, the system:

1. Detects which column was edited
2. Checks if the value matches trigger values:

   * `"Yes"`
   * `"No"`
   * `"Done"`
   * `TRUE` (checkbox)
3. Maps that Status column to its corresponding Actual Timestamp column
4. Writes current timestamp
5. Only writes if the timestamp cell is empty (write-once rule)

---

# System Flow (Mermaid Diagram)

```mermaid
flowchart TD
    A[User edits a Status cell] --> B[Trigger detects edit]
    B --> C{Is value Yes / No / Done / TRUE?}
    C -->|No| D[Do Nothing]
    C -->|Yes| E[Identify mapped Actual column]
    E --> F{Is timestamp cell empty?}
    F -->|No| G[Do Nothing - Preserve existing data]
    F -->|Yes| H[Write current Date-Time]
```

---

# Planning Flow Logic

```mermaid
flowchart TD
    A[Base Date] --> B[Add TAT or Lead Time]
    B --> C{Within Working Hours?}
    C -->|Yes| D[Return Planned Timestamp]
    C -->|No| E[Shift to Next Working Day]
    E --> F[Adjust to Opening Hour]
    F --> D
```

---

# Design Principles

### ✅ Separation of Concerns

* Planning logic handles calculated dates
* Timestamp logic handles actual execution tracking

### ✅ Write-Once Timestamp

Prevents accidental overwriting of actual completion time.

### ✅ Explicit Column Mapping

Each Status column has a fixed corresponding Actual column.

### ✅ Trigger-Based Execution

Runs automatically on edit — no manual action required.

---

# What This System Ensures

* Accurate SLA tracking
* Clean audit trail
* Reliable workflow progression
* No dependency on manual time entry
* Scalable multi-stage process tracking

---

If you’d like, I can now generate:

* A **clean architecture diagram**
* A **high-level system architecture section**
* Or a **professional enterprise-style documentation version**

Just tell me the level of depth you want.
