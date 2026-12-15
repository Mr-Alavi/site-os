SITE OS — MASTER PLAN

1. Project Identity

- Product Name: SITE OS
- Owner: Mr Alavi
- Version: 1.0.0
- Platform: Progressive Web App (PWA)
- Primary Device: Android
- Language: Persian
- Layout: RTL
- Currency: Iranian Toman
- Hosting: GitHub Pages
- Repository: Mr-Alavi/site-os
- Status: Design Approved / Development Not Started

2. Main Mission

SITE OS is a personal construction management system designed to manage multiple construction projects from one mobile application.

The system must simplify daily construction operations, workforce management, financial tracking, material inventory, scheduling and reporting.

The application must prioritize accuracy, simplicity, speed and reliability.

3. Permanent Project Decisions

These decisions are fixed unless the owner explicitly approves a change.

- Multi-project management.
- Full workforce management.
- Toman as the primary currency.
- Persian RTL interface.
- Mobile-first design.
- Dark theme by default.
- Offline-first operation.
- Android PWA installation.
- GitHub Pages deployment.
- Modular and maintainable architecture.
- No unnecessary features or complexity.

4. Main Modules

1. Dashboard
2. Project Management
3. Daily Site Reports
4. Workforce Management
5. Attendance Management
6. Payroll Management
7. Project Finance
8. Material Inventory
9. Tasks and Scheduling
10. Documents and Photos
11. Reports and Analytics
12. Settings and Backup

5. Multi-Project Architecture

The application must support multiple independent construction projects.

Each project must have:

- Unique project ID.
- Project name.
- Client information.
- Location.
- Start date.
- Planned completion date.
- Budget.
- Project status.
- Assigned workers.
- Daily reports.
- Expenses and incomes.
- Inventory records.
- Tasks and documents.

All project-related data must be associated with the correct project ID.

Data from different projects must never be mixed.

6. Workforce Management

Each worker must have a personal record.

Required features:

- Full name.
- Phone number.
- Job title.
- Daily wage.
- Hourly wage.
- Project assignment.
- Attendance history.
- Overtime records.
- Advances.
- Payments.
- Outstanding balance.
- Settlement history.

Workers can participate in multiple projects.

Attendance and payroll records must always be project-specific.

7. Payroll Calculation Rules

The payroll engine must support:

- Daily wages.
- Hourly wages.
- Overtime hours.
- Configurable overtime multiplier.
- Advances.
- Partial payments.
- Final settlement.

Work earned and money actually paid must be stored separately.

All financial calculations must be traceable.

Never overwrite historical payroll records without an audit trail.

8. Financial Management

Each project must have independent financial records.

Supported transactions:

- Income.
- Expenses.
- Worker payments.
- Material purchases.
- Advances.
- Debts.
- Receivables.
- Adjustments.

Dashboard financial values must be calculated from actual transaction records.

Do not treat unpaid expenses as paid expenses.

Do not count worker advances twice.

9. Inventory Management

The inventory module must support:

- Material registration.
- Purchase records.
- Incoming quantities.
- Outgoing quantities.
- Material consumption.
- Current stock.
- Unit of measurement.
- Purchase prices.
- Inventory transaction history.
- Low-stock alerts.

Inventory changes must be traceable.

10. Daily Site Reports

Daily reports must include:

- Project.
- Date.
- Weather information (optional).
- Workers present.
- Activities performed.
- Work progress.
- Problems and incidents.
- Materials consumed.
- Expenses.
- Photos.
- Notes.

Reports must be editable with an audit history.

11. Task Management

Each task must support:

- Title.
- Description.
- Project ID.
- Responsible person.
- Start date.
- Deadline.
- Priority.
- Status.
- Completion percentage.

Overdue tasks must be identifiable.

12. Technical Architecture

Core technologies:

- HTML5
- CSS3
- Vanilla JavaScript
- IndexedDB
- Service Worker
- Web App Manifest

No unnecessary frameworks or dependencies.

The application must work offline for supported local operations.

13. Initial File Structure

SITE-OS/

- index.html
- manifest.json
- sw.js
- css/app.css
- js/app.js
- js/database.js
- js/engine.js
- js/modules.js
- js/ui.js
- PROJECT_CONTROL/MASTER_PLAN.md
- PROJECT_CONTROL/CURRENT_STATE.md
- PROJECT_CONTROL/CHANGELOG.md
- PROJECT_CONTROL/NEXT_TASK.md

New files may only be added when technically justified.

14. User Interface Standards

- Persian language.
- RTL layout.
- Vazirmatn typography.
- Dark graphite background.
- Cyan primary accent.
- Green for income and success.
- Red for expenses and errors.
- Orange for warnings.
- Mobile-first responsive layout.
- Touch-friendly controls.
- Bottom navigation.
- Fast data entry.
- Accessible contrast.

15. Database and Data Safety

IndexedDB is the primary local database.

Requirements:

- Unique identifiers.
- Database versioning.
- Data validation.
- Referential integrity.
- Backup to JSON.
- Restore from JSON.
- Protection against accidental deletion.
- Audit history for important changes.
- Proper handling of images and documents.

GitHub repository must never contain private project records or personal financial information.

GitHub Pages is for hosting the application, not private data storage.

16. Development Rules

These rules are mandatory.

1. Always inspect the latest source files before editing.
2. Never assume previous code is still unchanged.
3. Prepare a change plan before implementation.
4. Modify only necessary files.
5. Never rewrite entire files without technical justification and owner approval.
6. Never remove existing features without owner approval.
7. Check dependencies between modified files.
8. Test every implemented feature.
9. Preserve working functionality.
10. Maintain Git history and recoverable versions.
11. Update project documentation after each completed phase.

17. AI Collaboration Protocol

ChatGPT responsibilities:

- Software architecture.
- Planning.
- Technical decisions.
- Code review.
- Bug analysis.
- Gemini implementation prompts.
- Quality control.

Gemini responsibilities:

- Code implementation.
- File creation.
- Controlled modifications.
- Bug fixing.
- Implementation testing.

GitHub is the authoritative source of project code.

Project documentation is the authoritative source of project decisions and progress.

Conversation memory must never be treated as the only project record.

18. Development Roadmap

Phase 1: Core Architecture and Dashboard.

Phase 2: Project Management and Daily Reports.

Phase 3: Workforce and Attendance.

Phase 4: Payroll and Financial Management.

Phase 5: Inventory and Materials.

Phase 6: Tasks and Scheduling.

Phase 7: Documents and Reports.

Phase 8: Backup, Testing and Deployment.

Each phase requires testing and approval before proceeding.

19. Project Continuity System

The following files must be maintained:

- MASTER_PLAN.md
- CURRENT_STATE.md
- CHANGELOG.md
- NEXT_TASK.md

At the beginning of every new development session:

1. Read MASTER_PLAN.md.
2. Read CURRENT_STATE.md.
3. Read CHANGELOG.md.
4. Read NEXT_TASK.md.
5. Inspect the latest source files.
6. Confirm the next task before editing.

At the end of every development session, update all relevant project records.

20. Current Status

Project creation: Completed.

Repository creation: Completed.

Master plan: Being established.

Application code: Not started.

Database: Not implemented.

Dashboard: Not implemented.

Current phase: Phase 1.

Next objective: Finalize the database schema and dashboard design before implementation.

---

PROJECT PRINCIPLE

ONE PROJECT.

ONE SOURCE OF TRUTH.

CONTROLLED DEVELOPMENT.

NO UNNECESSARY REWRITES.

NO LOST DECISIONS.

EVERY CHANGE MUST BE TRACEABLE.
