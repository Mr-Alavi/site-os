SITE OS — APPLICATION ARCHITECTURE

Version: 1.0.0
Status: Architecture Proposal
Platform: Android PWA
Language: Persian RTL
Architecture: Modular Monolithic
Database: IndexedDB

---

1. Architecture Principles

1. One application, one source of truth.
2. Modular code with clear responsibilities.
3. No direct database access from UI.
4. All financial calculations must use dedicated engines.
5. Offline-first operation.
6. Minimal file count.
7. No unnecessary dependencies.
8. Existing features must remain functional during updates.
9. All modules must follow the approved database schema.

2. Initial Source File Structure

SITE-OS/

- index.html
- manifest.json
- sw.js
- css/
  - app.css
- js/
  - app.js
  - database.js
  - engine.js
  - modules.js
  - ui.js
- PROJECT_CONTROL/

No additional source files without technical justification.

3. Core System Components

A. app.js — Application Controller

Responsibilities:

- Application initialization.
- Module registration.
- Navigation management.
- Global application state.
- Active project selection.
- Event coordination.
- Error handling.
- Application lifecycle.

B. database.js — Database Manager

Responsibilities:

- IndexedDB initialization.
- Database version management.
- Schema creation.
- Database migrations.
- CRUD operations.
- Index management.
- Data validation integration.
- Backup and restore.
- Atomic transactions.

Rules:

- Only DatabaseManager communicates directly with IndexedDB.
- UI must never access IndexedDB directly.
- Database changes must preserve existing records.

C. engine.js — Business Logic Engines

Contains independent logical engines:

1. FinancialEngine
   
   - Income calculations.
   - Expense calculations.
   - Payroll calculations.
   - Overtime calculations.
   - Advances and settlements.
   - Financial summaries.

2. WorkforceEngine
   
   - Worker assignments.
   - Attendance calculations.
   - Working hours.
   - Overtime records.

3. InventoryEngine
   
   - Stock calculations.
   - Material consumption.
   - Inventory balances.
   - Low-stock detection.

4. ProjectEngine
   
   - Project statistics.
   - Project progress.
   - Project summaries.

Rules:

- Engines must not manipulate the UI.
- Engines must not access IndexedDB directly.
- Calculations must be independently testable.
- Financial calculations must use integer Toman amounts.

D. modules.js — Application Modules and Services

Contains application-level modules:

- DashboardModule.
- ProjectModule.
- WorkforceModule.
- AttendanceModule.
- PayrollModule.
- FinanceModule.
- InventoryModule.
- TaskModule.
- DailyReportModule.
- DocumentModule.
- AnalyticsModule.
- SettingsModule.

Responsibilities:

- Receiving user actions.
- Validating application operations.
- Calling DatabaseManager.
- Calling appropriate engines.
- Returning processed results.
- Coordinating related database changes.

E. ui.js — User Interface Layer

Responsibilities:

- Rendering screens.
- Rendering reusable components.
- Modal management.
- Form handling.
- Lists and tables.
- Notifications.
- Loading states.
- Empty states.
- Error messages.

Rules:

- UI must remain separate from business logic.
- UI must not calculate payroll independently.
- UI must not write directly to the database.

4. Dependency Architecture

Application flow:

USER
↓
UI LAYER
↓
APPLICATION CONTROLLER
↓
APPLICATION MODULES / SERVICES
↓
BUSINESS ENGINES
↓
DATABASE MANAGER
↓
INDEXEDDB

Important:

Business engines receive validated data and return calculation results.

Application services coordinate database operations and business logic.

DatabaseManager handles persistent storage.

No circular dependencies are allowed.

5. Navigation Architecture

Main navigation:

1. Dashboard
2. Projects
3. Workforce
4. Finance
5. More

More section:

- Attendance.
- Payroll.
- Inventory.
- Daily Reports.
- Tasks.
- Documents.
- Analytics.
- Settings.

Project selector:

- All Projects.
- Individual Project.
- Active Project.

All project-specific screens must respect the selected project context.

6. Global Application State

Global state:

- activeProjectId
- currentModule
- currentView
- isOnline
- isLoading
- notificationState
- databaseReady

Rules:

- State changes must pass through the application controller.
- Active project context must be consistent.
- Navigation must not reset stored data.
- Screen rendering must not modify business records.

7. Data Access Rules

All modules must use application services.

Application services must use DatabaseManager.

Business engines must receive input data rather than reading the database.

All financial operations must be validated.

Important changes must generate audit records.

8. Offline Architecture

- IndexedDB stores application data.
- Service Worker caches application assets.
- Core features work without internet.
- Data must remain available after application restart.
- Backup and restore must work offline.
- GitHub Pages provides application hosting only.

No private project records may be uploaded to GitHub.

9. User Interface Standards

- Persian language.
- RTL layout.
- Mobile-first.
- Dark theme by default.
- Vazirmatn font.
- Graphite background.
- Cyan primary accent.
- Green for income.
- Red for expenses.
- Orange for warnings.
- Touch-friendly navigation.
- Responsive bottom navigation.

10. Error Handling

Every application operation must support:

- Input validation.
- Database error handling.
- Calculation error handling.
- User-friendly error messages.
- Recovery from interrupted operations.

Financial operations must never silently fail.

11. Development and Testing Rules

Before modifying code:

1. Inspect current source files.
2. Inspect relevant dependencies.
3. Define exact files to modify.
4. Define expected behavior.
5. Implement the smallest necessary change.
6. Test affected features.
7. Verify existing features.
8. Update project documentation.

No uncontrolled full-file rewrites.

12. Architecture Approval Checklist

- [ ] File structure approved.
- [ ] Database layer approved.
- [ ] Business engines approved.
- [ ] Application services approved.
- [ ] Navigation approved.
- [ ] Global state approved.
- [ ] Offline architecture approved.
- [ ] Testing strategy approved.

13. Implementation Status

Architecture design: Proposed.

Database design: Approved.

Application code: Not started.

Dashboard: Not started.

Testing: Not started.

Next milestone: Final technical review and dashboard design.

---

SITE OS DEVELOPMENT PRINCIPLE:

ONE DATABASE.

ONE APPLICATION CONTROLLER.

SEPARATE BUSINESS ENGINES.

CONTROLLED MODULES.

NO DIRECT DATABASE ACCESS FROM UI.

NO UNNECESSARY FILES.

NO UNCONTROLLED CODE CHANGES.
