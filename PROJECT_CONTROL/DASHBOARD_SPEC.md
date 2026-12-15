SITE OS — DASHBOARD SPECIFICATION

Version: 1.0.0
Status: Design Approved
Module: Dashboard
Platform: Mobile-First PWA
Language: Persian (RTL)
Currency: Toman
Theme: Modern Financial Management

---

1. Design Philosophy

The dashboard must provide a professional financial management experience.

Design priorities:

- Financial clarity.
- Fast access to important information.
- Balanced information density.
- Clear project overview.
- Easy mobile interaction.
- Minimal visual clutter.

The dashboard must feel like a professional construction management and financial application.

2. Global Dashboard Configuration

Setting| Final Value
Project Mode| All Projects
Charts| Both
Navigation| Bottom Navigation
Information Density| Balanced
Theme| Dark
Direction| RTL
Currency| Toman

3. Visual Design System

Background: Dark Graphite
Primary Surface: Elevated Graphite
Primary Accent: Cyan
Income: Green
Expenses: Red
Warnings: Orange
Text: White and Neutral Gray
Font: Vazirmatn

Design characteristics:

- Modern financial UI.
- Subtle glass effects.
- Rounded cards.
- Thin borders.
- Clear typography.
- Consistent spacing.
- Touch-friendly controls.

Avoid excessive gradients, unnecessary animations and oversized cards.

4. Dashboard Layout

Section 01 — Application Header

Components:

- SITE OS identity.
- Current date.
- Notification icon.
- Settings shortcut.

Section 02 — Project Overview

Display:

- All Projects selector.
- Total number of projects.
- Active projects.
- Completed projects.
- Projects requiring attention.

Default selection: All Projects.

Changing the project selection must update all project-dependent dashboard information.

Section 03 — Financial Summary

Display four primary financial indicators:

1. Total Project Budget.
2. Total Actual Expenses.
3. Total Recorded Income.
4. Remaining Budget.

Each indicator must have:

- Clear title.
- Formatted Toman amount.
- Relevant visual indicator.
- Supporting comparison where available.

Financial calculations must use actual database records.

Unpaid expenses must not be treated as paid expenses.

Section 04 — Financial Charts

Two charts are mandatory.

Chart A — Income and Expense Trend

- Line chart.
- Income series.
- Expense series.
- Time-based comparison.
- Selectable time range.

Chart B — Project Financial Comparison

- Bar chart.
- One category per project.
- Budget versus actual expenses.
- Clear project labels.
- Readable mobile layout.

Both charts must respond to the active project selection and reporting period.

Section 05 — Workforce Overview

Display:

- Total registered workers.
- Workers currently assigned.
- Today's attendance.
- Absent workers.
- Pending payroll amount.

Provide shortcuts to workforce and attendance management.

Section 06 — Project Performance

Display project cards containing:

- Project name.
- Project status.
- Budget.
- Actual expenses.
- Completion percentage.
- Progress indicator.

Selecting a project opens its detailed management view.

Section 07 — Quick Actions

Primary shortcuts:

- Add Project.
- Register Attendance.
- Add Expense.
- Add Income.
- Create Daily Report.
- Add Worker.

Quick actions must open the corresponding data-entry interface.

Section 08 — Alerts and Notifications

Display important alerts:

- Overdue tasks.
- Low inventory.
- Pending payments.
- Payroll requiring settlement.
- Project budget warnings.

Only relevant and actionable alerts should appear.

5. Bottom Navigation

The bottom navigation is permanent on the main application views.

Primary navigation:

1. Dashboard.
2. Projects.
3. Operations.
4. Finance.
5. More.

The active destination must be visually identifiable.

Additional modules must remain accessible through More.

6. Information Density

Density: Balanced.

Rules:

- No excessive empty space.
- No overcrowded information.
- Financial cards must remain readable.
- Charts must be compact but useful.
- Important information must appear before secondary information.
- Vertical scrolling is allowed.
- Bottom navigation must remain accessible.

7. Data Integrity

Dashboard values must never be manually duplicated or independently stored.

All figures must be calculated from their authoritative database records.

Rules:

- Project data must remain isolated.
- All Projects mode must aggregate eligible project records.
- Deleted records must not affect totals.
- Income and expenses must remain separate.
- Worker earnings and actual payments must remain separate.
- Advances must never be counted twice.
- Missing data must not be presented as zero without clarification.

8. Interaction Requirements

- Project selector updates dashboard data.
- Chart period selector updates both charts.
- Financial cards can open relevant financial details.
- Project cards open project details.
- Quick actions open their corresponding forms.
- Notifications open the relevant module.
- Bottom navigation changes the active application view.

All interactions must work on Android touch screens.

9. Responsive Requirements

Primary target: Android mobile phones.

Requirements:

- Mobile-first layout.
- RTL compatibility.
- Responsive financial cards.
- Readable chart labels.
- No horizontal page overflow.
- Fixed bottom navigation.
- Proper safe-area spacing.

10. Technical Constraints

- HTML5.
- CSS3.
- Vanilla JavaScript.
- IndexedDB.
- Modular architecture.
- Offline-first operation.
- No unnecessary dependencies.

The dashboard must communicate with application services.

UI components must never directly manipulate database records.

11. Implementation Restrictions

- Do not implement the entire application in one file.
- Do not modify existing architecture without approval.
- Do not introduce duplicate data models.
- Do not use mock values as real financial data.
- Do not remove existing project decisions.
- Implement and test one controlled module at a time.

12. Acceptance Criteria

The dashboard is approved for implementation when:

- All Projects mode works correctly.
- Project filtering updates all relevant sections.
- Both charts display correct database-derived values.
- Financial totals are accurate.
- Workforce information is project-aware.
- Quick actions navigate correctly.
- Bottom navigation works.
- Mobile layout has no overflow.
- Offline dashboard access works for locally available data.

---

FINAL DESIGN DECISION

Dashboard Style: Modern Financial Management.

Project Mode: All Projects.

Charts: Line + Bar.

Navigation: Bottom.

Density: Balanced.

Implementation Status: Pending.

Next Step: Dashboard Architecture Review and Controlled Implementation.
