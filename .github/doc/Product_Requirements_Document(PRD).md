# **Product Requirements Document (PRD)**

**Feature**: Internal Task Management System  
 **Branch**: `001-build-an-internal`  
 **Created**: September 27, 2025  
 **Status**: Draft

---

## **1\. Purpose**

The system enables a single organization to manage tasks with role-based access, structured workflows, notifications, and reporting. Goal: increase transparency, reduce lead time, improve on-time delivery.

---

## **2\. Scope**

### **In Scope**

* User Management (RBAC, email verification, password reset, lifecycle)

* Task Management (creation, assignment, workflow, submission, review)

* Notifications (assignments, feedback, deadline alerts)

* Reporting & Dashboard (filters, exports, KPIs)

* Logging & Audit (TaskLog with retention rules)

### **Out of Scope**

* Multi-tenant support

* Budget management

* Resource planning

---

## **3\. Users and Roles**

* **Admin**: Manage users, view system logs

* **Manager**: Create/assign/review tasks, access team reports

* **Staff**: Work on assigned tasks, submit deliverables

---

## **4\. Key Features**

### **4.1 User Management**

* Register new users with email verification

* Password reset via secure email link

* Role-based permissions (Admin/Manager/Staff)

* Deactivate users (reassign tasks, block login, log action)

### **4.2 Task Management**

* Create task with title, description, priority, deadline

* Assign task to one or many users

* Status workflow: `pending → in_progress → done → completed` (cancel at any stage)

* Submissions with attachments (≤50MB/file, max 10, restricted formats) and comments

* Review: approve → completed, reject → back to in\_progress with feedback

### 

### **4.3 Notifications**

* On assignment

* On manager feedback

* Before deadlines: 1 week, 48h, 24h

### **4.4 Reporting & Dashboard**

* Role-specific dashboards

* Filters: status, assignee, date, priority

* Export reports: CSV, XLSX, PDF

* KPIs: On-time %, Lead time avg, Overdue count, Weekly throughput

* Dashboard refresh every 60s, manual option

### **4.5 Logging & Audit**

* TaskLog records: created, assigned, status changed, submitted, reviewed

* Retention: 1 year

* Access: Admin full, Manager team scope

---

## 

## **5\. Functional Requirements (FR)**

### **User Management**

* **FR-001**: Register new users with email, name, role

* **FR-002**: Email verification before first login

* **FR-003**: Role-based access (Admin, Manager, Staff)

* **FR-004**: Password reset via secure email link

* **FR-005**: Maintain user profiles

* **FR-026**: Deactivate users, reassign tasks, log actions

### **Task Management**

* **FR-006**: Create tasks with title, description, priority, deadline

* **FR-007**: Assign tasks to one or more users

* **FR-008**: Enforce task workflow

* **FR-009**: Only assignees can move pending → in\_progress

* **FR-010**: Only assignees can submit work (done)

### **Task Submission & Review**

* **FR-011**: Allow submissions with comments, attachments (≤50MB, max 10, restricted formats)

* **FR-012**: Managers/Admins can review done tasks

* **FR-013**: Approve → completed

* **FR-014**: Reject → in\_progress with feedback

* **FR-015**: Preserve submission history

### 

### **Notifications**

* **FR-016**: Notify on assignment

* **FR-017**: Notify on review feedback

* **FR-018**: Notify before deadlines (1w, 48h, 24h)

* **FR-019**: Deliver via email and in-app

### **Reporting & Analytics**

* **FR-020**: Dashboard by role

* **FR-021**: Filters: status, assignee, date, priority

* **FR-022**: Export in CSV, XLSX, PDF

* **FR-023**: Show KPIs (On-time %, Lead time avg, Overdue count, Weekly throughput)

### **Audit & Logging**

* **FR-024**: Log all task actions

* **FR-025**: Maintain audit trail with details, 1-year retention

---

## 

## **6\. Key Entities**

* **User**: email, name, role, verification, contact info

* **Task**: title, description, priority, deadline, status, creator, timestamps

* **TaskAssignment**: links tasks to users

* **TaskSubmission**: submission with attachments, comments

* **TaskReview**: review decision, comments, timestamp

* **Attachment**: file metadata, restrictions enforced

* **Notification**: recipient, type, status

* **TaskLog**: audit records with user, action, entity, timestamp

---

## **7\. User Scenarios**

### **Admin**

* Creates user, assigns role, manages lifecycle

* Deactivates leaver, reassigns open tasks

### **Manager**

* Creates task, assigns to staff

* Reviews submissions, approves or rejects

* Exports team performance reports

### 

### **Staff**

* Accepts assigned task, marks in\_progress

* Submits deliverables with comments and files

* Receives feedback, resubmits if rejected

---

## **8\. Edge Cases**

* Task overdue → marked as overdue, no extra reminders

* User leaves → tasks reassigned

* Upload fails → error shown, retry possible

* Multiple managers review → first review applied

* Notification fails → retry and log

---

## **9\. KPIs**

* On-time task completion %

* Average lead time

* Overdue task count

* Weekly throughput

---

## 

## **10\. Acceptance Criteria**

* All FR-001 to FR-026 implemented and testable

* Dashboards show accurate data per role

* Reports export correctly in all formats

* Notifications trigger at defined events and times

* Audit logs persist for 1 year with scoped access

