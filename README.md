# Task Register — Manager Console

A lightweight, fully responsive front-end demonstration of a relational **Task Management System**. This application models a secure manager workflow for assigning, reviewing, and updating employee tasks, complete with mock relational database entities linked via foreign keys.

---

## Technical Concept and Data Lifecycle
This project is an **in-memory, front-end only simulation**. It represents the client-side user interface of a dashboard that would typically interact with a relational database (such as PostgreSQL or MySQL) through a secure backend API. 

* **Persistence:** All application state lives strictly within short-term memory (`JavaScript` objects) for the active browser tab session[cite: 2]. Reloading the page resets all tables back to their default seed states.
* **Network Impact:** The application runs entirely client-side. No actual server, database, or external network requests are executed.

---

## Access Credentials

To access the management console, input the following administrative credentials on the sign-in screen:

* **Username:** `manager`
* **Password:** `Manager@123`

> **Security Note:** There is no self-registration or signup route built into the application. Access is strictly reserved for pre-provisioned manager accounts, mimicking automated out-of-band enterprise provisioning[cite: 1, 2].

---

## Relational Schema Architecture

The application core mirrors a normalized, relational database structure containing two interconnected tables[cite: 1, 2]:

### 1. The `Task_Titles` Table (Lookup Table)
Stores the master directory of permissible task categories[cite: 2].
| Column | Data Type | Constraint / Description |
| :--- | :--- | :--- |
| `ID` | Integer | **Primary Key** — Uniquely identifies the task category[cite: 2]. |
| `Title` | String | The human-readable designation of the task[cite: 2]. |

**Default Seed Data:**[cite: 2]
* `1` — Excel Sheet Completion[cite: 1, 2]
* `2` — Coding[cite: 1, 2]
* `3` — Testing[cite: 1, 2]
* `4` — ER Diagram[cite: 1, 2]

### 2. The `Task_Management` Table (Transactional Table)
Tracks explicit assignments allocated to active staff members[cite: 2].
| Column | Data Type | Constraint / Description |
| :--- | :--- | :--- |
| `ID` | Integer | **Primary Key** — Uniquely identifies the assignment instance[cite: 2]. |
| `Employee_Name` | String | The full name of the assigned staff member[cite: 1, 2]. |
| `Task_Title_ID` | Integer | **Foreign Key** — Maps directly to `Task_Titles.ID`[cite: 1, 2]. |
| `Completed` | Boolean | Binary flag tracking execution status (`true` / `false`)[cite: 2]. |

---

## Core System Functionality

### Role-Based Access Control Simulation
* The main dashboard workspace remains hidden until a valid cryptographic match is verified by the form handler[cite: 1, 2].
* Includes interactive simulation controls to preview the viewport as either a **Manager** (Full Read-Write) or an **Employee** (Read-Only View)[cite: 1, 2].
* Under-the-hood data guards protect state changes; state mutations are blocked programmatic level if the authenticated manager context is missing[cite: 1].

### Relational In-Memory Join Queries
The application dynamic engine replicates server-side relational queries by processing mapping lookups directly on the structural objects, matching the exact operation of a standard SQL clause[cite: 2]:

```sql
SELECT tm.ID, tm.Employee_Name, tt.Title, tm.Completed
FROM Task_Management tm
JOIN Task_Titles tt ON tm.Task_Title_ID = tt.ID
ORDER BY tm.ID DESC;
