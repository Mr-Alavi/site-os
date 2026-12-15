SITE OS — DATABASE SCHEMA

Version: 1.0.0
Status: Approved Design
Database: IndexedDB
Currency: Toman
Architecture: Multi-Project

---

1. Database Principles

- Every record has a unique ID.
- Every project-related record has a projectId.
- Worker profiles are global.
- Worker assignments are project-specific.
- Financial records must be traceable.
- Historical rates must never change retroactively.
- Deleting important records requires confirmation.
- All financial amounts are stored as integers in Toman.

2. Database Object Stores

01. projects

Fields:

- id
- name
- clientName
- clientPhone
- location
- startDate
- plannedEndDate
- actualEndDate
- budget
- status
- description
- createdAt
- updatedAt

02. workers

Fields:

- id
- fullName
- phone
- nationalId (optional)
- jobTitle
- workerType
- defaultWageMode
- defaultDailyRate
- defaultHourlyRate
- overtimeMultiplier
- standardDailyHours
- isActive
- notes
- createdAt
- updatedAt

workerType:

- employee
- contractor

wageMode:

- daily
- hourly
- contract

03. assignments

Connects workers to projects.

Fields:

- id
- projectId
- workerId
- wageMode
- dailyRate
- hourlyRate
- overtimeMultiplier
- standardDailyHours
- startDate
- endDate
- status
- createdAt

A worker can have multiple project assignments.

Each assignment can have independent wage settings.

04. attendance

Fields:

- id
- projectId
- workerId
- assignmentId
- date
- attendanceMode
- checkIn
- checkOut
- regularHours
- overtimeHours
- workedDays
- status
- description
- approvedAt
- createdAt
- updatedAt

attendanceMode:

- daily
- hourly

Rules:

- Daily attendance records one working day.
- Hourly attendance records actual working hours.
- Overtime is stored separately.
- Duplicate attendance must be prevented.
- Attendance must belong to an active assignment.

05. contracts

Fields:

- id
- projectId
- contractorId
- title
- contractNumber
- contractAmount
- startDate
- endDate
- paymentMethod
- description
- status
- createdAt
- updatedAt

06. contractStatements

Fields:

- id
- contractId
- projectId
- contractorId
- statementNumber
- description
- progressPercentage
- grossAmount
- deductions
- netAmount
- approvalStatus
- statementDate
- createdAt

07. payrollPeriods

Fields:

- id
- projectId
- periodStart
- periodEnd
- status
- totalEarned
- totalPaid
- totalOutstanding
- createdAt
- approvedAt

08. payrollItems

Fields:

- id
- payrollPeriodId
- projectId
- workerId
- assignmentId
- wageMode
- dailyRateSnapshot
- hourlyRateSnapshot
- overtimeMultiplierSnapshot
- workedDays
- regularHours
- overtimeHours
- baseAmount
- overtimeAmount
- contractAmount
- deductions
- advancesApplied
- netPayable
- createdAt

Rules:

- Every payroll item stores historical wage snapshots.
- Payroll calculations must be reproducible.
- Approved payroll must not be silently modified.
- Corrections require adjustment records.

09. advances

Fields:

- id
- projectId
- workerId
- assignmentId
- amount
- date
- description
- status
- createdAt

10. transactions

Fields:

- id
- projectId
- type
- category
- amount
- date
- relatedWorkerId
- relatedContractId
- relatedPayrollId
- description
- paymentMethod
- referenceId
- status
- createdAt

type:

- income
- expense

11. payments

Fields:

- id
- projectId
- recipientId
- recipientType
- relatedPayrollId
- relatedContractId
- amount
- date
- paymentMethod
- description
- referenceNumber
- createdAt

Payments are separate from earned wages and contract obligations.

12. materials

Fields:

- id
- name
- category
- unit
- description
- createdAt

13. inventoryTransactions

Fields:

- id
- projectId
- materialId
- type
- quantity
- unitPrice
- totalPrice
- date
- description
- createdAt

type:

- incoming
- outgoing
- adjustment

14. dailyReports

Fields:

- id
- projectId
- date
- weather
- activities
- progress
- problems
- workerCount
- materialNotes
- expenses
- photos
- createdAt
- updatedAt

15. tasks

Fields:

- id
- projectId
- title
- description
- assignedWorkerId
- priority
- status
- startDate
- deadline
- completionPercentage
- createdAt
- updatedAt

16. documents

Fields:

- id
- projectId
- title
- category
- fileName
- mimeType
- fileData
- relatedEntityId
- createdAt

17. auditLogs

Fields:

- id
- entityType
- entityId
- projectId
- action
- previousData
- newData
- timestamp

18. settings

Fields:

- id
- key
- value
- updatedAt

---

3. Important Database Relationships

- Project → Workers through Assignments.
- Worker → Attendance.
- Assignment → Attendance.
- Project → Payroll Periods.
- Payroll Period → Payroll Items.
- Worker → Advances.
- Contractor → Contracts.
- Contract → Contract Statements.
- Project → Transactions.
- Project → Materials Inventory.
- Project → Daily Reports.
- Project → Tasks.
- All important entities → Audit Logs.

4. Payroll Calculation Engine

Daily Wage

Base Amount = Worked Days × Daily Rate

Hourly Wage

Base Amount = Regular Hours × Hourly Rate

Overtime

For daily wage:

Hourly Base Rate = Daily Rate ÷ Standard Daily Hours

For hourly wage:

Hourly Base Rate = Hourly Rate

Overtime Amount = Overtime Hours × Hourly Base Rate × Overtime Multiplier

Contractor

Contract Payments are calculated independently through approved contract statements.

Net Payable

Net Payable = Base Amount + Overtime Amount + Approved Adjustments - Applicable Deductions - Advances Applied

Advances already paid must not be counted as new payments.

5. Data Integrity Rules

1. Prevent duplicate attendance records.
2. Prevent negative inventory quantities unless explicitly approved.
3. Prevent duplicate payment records.
4. Preserve approved payroll history.
5. Preserve historical wage snapshots.
6. Prevent mixing project financial records.
7. Use atomic database transactions for related financial changes.
8. Use soft deletion for important records.
9. Validate all financial inputs.
10. Maintain audit history.

6. IndexedDB Index Strategy

Required indexes:

- projects: status
- workers: fullName, phone, isActive
- assignments: projectId, workerId, status
- attendance: projectId, workerId, date, assignmentId
- contracts: projectId, contractorId, status
- contractStatements: contractId, projectId, approvalStatus
- payrollPeriods: projectId, periodStart
- payrollItems: payrollPeriodId, workerId, projectId
- advances: projectId, workerId, date
- transactions: projectId, type, date
- payments: projectId, recipientId, relatedPayrollId
- inventoryTransactions: projectId, materialId, date
- dailyReports: projectId, date
- tasks: projectId, status, deadline
- documents: projectId, category
- auditLogs: entityType, entityId, timestamp

7. Database Safety

- Database versioning is mandatory.
- Migrations must preserve existing data.
- JSON backup and restore are mandatory.
- Restore must validate the incoming data.
- Important changes must be recoverable.
- Private business information must never be committed to GitHub.

8. Final Architecture Decision

IndexedDB is the primary local database.

All modules must use a centralized DatabaseManager.

Business calculations must be handled by separate engines.

UI components must never directly manipulate database records.

All database writes must pass through validated application services.

---

DESIGN STATUS

Database architecture: Approved.

Payroll models: Approved.

Attendance models: Approved.

Multi-project relationships: Approved.

Implementation: Not started.

Next milestone: Review database schema and define application service architecture.
