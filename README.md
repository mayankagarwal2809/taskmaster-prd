# 🧩 Product Requirements Document (PRD)
## TaskMaster — GUI Task Management Application
**Version:** 1.0  
**Author:** [Your Name]  
**Date:** October 2025  

---

## 1) Overview

### 1.1 Purpose
A GUI-based task manager that lets users create **Task Lists**, group **Tasks under Topics**, and manage **priority, due dates, and completion**.

### 1.2 Goals
- Visual hierarchy: **Lists → Topics → Tasks**
- Fast CRUD on lists, topics, and tasks
- Prioritization and deadline tracking
- Clean, accessible interface

### 1.3 Out-of-Scope (v1)
- Collaboration / multi-user
- External calendar integrations
- Push notifications / reminders

---

## 2) Core Capabilities (v1)

| # | Capability | Detail | Priority |
|---|------------|--------|----------|
| 1 | Create/Modify/Delete **Task Lists** | Name, rename, and delete lists | Must-Have |
| 2 | **Topics** within a Task List | Create, name, rename, delete topics | Must-Have |
| 3 | **Tasks** under a Topic | Add, edit, delete tasks | Must-Have |
| 4 | **Priority** at task level | Low / Medium / High | Must-Have |
| 5 | **Due Date** at task level | Date picker; ISO date storage | Must-Have |
| 6 | **Mark as Done** | Toggle completion | Must-Have |
| 7 | **Delete Done** | Remove completed tasks (single/bulk) | Should-Have |

---

## 3) Functional Requirements

| ID | Requirement | Description |
|----|-------------|-------------|
| FR1 | Task List CRUD | Create, rename, delete lists with confirmation on delete |
| FR2 | Topic CRUD | Create, rename, delete topics; deleting a topic removes its tasks |
| FR3 | Task CRUD | Create, edit (title, notes), delete tasks |
| FR4 | Task Priority | Low / Medium / High with visual indicators |
| FR5 | Task Due Date | Store and display due date; sort by date (optional) |
| FR6 | Task Status | Mark task done/undone with checkbox/toggle |
| FR7 | Delete Completed | Delete individual done tasks or “Delete All Done” |
| FR8 | Persistence | LocalStorage (MVP) or DB (future) |
| FR9 | UI Layout | Left: Lists; Center: Topics; Right: Tasks |
| FR10 | Accessibility | Keyboard navigation for add/edit/delete; color contrast AA |

---

## 4) UX & UI

### 4.1 Layout
- **Left Sidebar:** Task Lists (create/rename/delete)
- **Main Panel:** Topics of selected list (create/rename/delete)
- **Right Panel:** Tasks of selected topic (add/edit/delete, mark done)

### 4.2 Task Card
- Title, Priority badge (🟥 High / 🟧 Medium / 🟩 Low), Due date (🗓 YYYY-MM-DD)
- Checkbox for done/undone
- Kebab menu: **Edit**, **Delete**

### 4.3 Interactions
- Inline rename for lists/topics
- Modal or prompt for add/edit
- Confirmations for destructive actions
- Filter/sort (optional): by **Priority**, **Due Date**

---

## 5) Non-Functional Requirements

| Category | Requirement |
|---------|-------------|
| Performance | Common UI actions < 500ms; initial load < 2s |
| Reliability | No data loss on refresh; graceful error handling |
| Scalability | Target: 100 lists / 500 topics / 10k tasks |
| Security | Local-only (v1); no PII beyond task text |
| Accessibility | Keyboard-first flows; color-blind-friendly badges |
| Compatibility | Modern browsers (Chromium, Firefox, Safari); responsive layout |

---

## 6) Analytics (Optional v1)
- # Lists/Topics/Tasks created
- % Tasks completed
- Time-to-complete (creation → done)

---

## 7) Success Metrics
- Task creation time < **5s**
- 7-day retention > **60%**
- Users completing ≥1 task/week > **70%**
- UI satisfaction > **8/10**

---

## 8) Risks & Mitigations
- **Over-complex UI:** keep v1 minimal; postpone drag-and-drop
- **Data loss (LocalStorage limits):** add export/import JSON; plan DB in v2
- **Color-only priority cues:** include text labels + icons

---

## 9) Roadmap
- **v1 (Now):** Lists/Topics/Tasks CRUD, Priority, Due Date, Done, Delete Done
- **v1.1:** Filters/sort; bulk actions; export/import JSON
- **v2:** Auth, cloud DB (Supabase), reminders, Kanban/Calendar view, collaboration

---

## 10) Deployment on Vercel
- Upload **`index.html`** (this PRD is also provided as `index.html`) at the repo root and deploy.
- Or publish `README.md` within a static/Next.js site.

© 2025 TaskMaster — Built for Better Focus.
