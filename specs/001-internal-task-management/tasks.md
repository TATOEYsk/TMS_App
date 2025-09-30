# Tasks: Internal Task Management System

**Input**: Design documents from `/specs/001-internal-task-management/`
**Prerequisites**: plan.md, research.md, data-model.md, contracts/api-specification.yaml, quickstart.md

## Execution Flow (main)
```
1. Load plan.md from feature directory ✓
   → Tech stack: .NET 8 backend, Flutter 3.x frontend
   → Libraries: EF Core, PostgreSQL, MediatR, GetX, JWT, Serilog
   → Structure: Clean Architecture (4 layers backend, 3 layers frontend)
2. Load design documents ✓
   → data-model.md: 8 core entities (User, Task, TaskAssignment, etc.)
   → contracts/: REST API specification with 40+ endpoints
   → quickstart.md: Setup procedures and validation scenarios
3. Generate tasks by 7-phase approach ✓
   → Phase 1: Foundations (Domain, Infrastructure, Application, API)
   → Phase 2: Task Flow (State machine, file upload, history)
   → Phase 3: Notifications (Outbox pattern, email, schedulers)
   → Phase 4: Reporting (KPIs, exports, dashboards)
   → Phase 5: Audit (TaskLog, retention, access control)
   → Phase 6: Frontend (Flutter, GetX, offline-first)
   → Phase 7: Tests & Hardening (Unit, Integration, Performance)
4. Task rules applied ✓
   → [P] for parallel execution when files don't conflict
   → TDD: Contract tests before implementation
   → Dependencies: Domain → Infrastructure → Application → API → Frontend
5. 52 numbered tasks generated with exact file paths
6. Dependencies and parallel execution documented
```

## Format: `[ID] [P?] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- Paths assume mobile + API architecture from plan.md

---

# PHASE 1: FOUNDATIONS (Backend Setup)

## 1.1: Project Structure & Dependencies
- [ ] T001 Create .NET solution and 4-layer Clean Architecture structure per quickstart.md
- [ ] T002 [P] Install core packages (EF Core, MediatR, AutoMapper, FluentValidation, Serilog)
- [ ] T003 [P] Install auth packages (JWT Bearer, BCrypt) and API packages (Swagger, ApiVersioning)
- [ ] T004 [P] Install test packages (xUnit, Testcontainers, WebApplicationFactory)
- [ ] T005 [P] Configure Docker Compose for PostgreSQL development environment

## 1.2: Domain Layer (Contract Tests First - TDD)
**CRITICAL: These tests MUST be written and MUST FAIL before ANY implementation**
- [ ] T006 [P] Contract test POST /api/v1/auth/register in tests/IntegrationTests/Controllers/AuthControllerTests.cs
- [ ] T007 [P] Contract test POST /api/v1/auth/login in tests/IntegrationTests/Controllers/AuthControllerTests.cs
- [ ] T008 [P] Contract test GET /api/v1/tasks in tests/IntegrationTests/Controllers/TasksControllerTests.cs
- [ ] T009 [P] Contract test POST /api/v1/tasks in tests/IntegrationTests/Controllers/TasksControllerTests.cs
- [ ] T010 [P] Contract test POST /api/v1/tasks/{id}/submit in tests/IntegrationTests/Controllers/TasksControllerTests.cs

## 1.3: Domain Entities (ONLY after contract tests are failing)
- [ ] T011 [P] BaseEntity abstract class in src/Domain/Entities/BaseEntity.cs
- [ ] T012 [P] User entity with UserRole enum in src/Domain/Entities/User.cs
- [ ] T013 [P] Task entity with enums (TaskStatus, TaskPriority) in src/Domain/Entities/Task.cs
- [ ] T014 [P] TaskAssignment entity in src/Domain/Entities/TaskAssignment.cs
- [ ] T015 [P] TaskSubmission entity in src/Domain/Entities/TaskSubmission.cs
- [ ] T016 [P] TaskReview entity with ReviewDecision enum in src/Domain/Entities/TaskReview.cs
- [ ] T017 [P] Attachment entity in src/Domain/Entities/Attachment.cs
- [ ] T018 [P] Notification entity with enums in src/Domain/Entities/Notification.cs
- [ ] T019 [P] TaskLog entity with LogAction enum in src/Domain/Entities/TaskLog.cs

## 1.4: Infrastructure Layer
- [ ] T020 AppDbContext with all entity configurations in src/Infrastructure/Data/AppDbContext.cs
- [ ] T021 [P] Entity configurations for User and Task in src/Infrastructure/Data/Configurations/
- [ ] T022 [P] Entity configurations for submissions and reviews in src/Infrastructure/Data/Configurations/
- [ ] T023 [P] Entity configurations for notifications and audit in src/Infrastructure/Data/Configurations/
- [ ] T024 Initial migration with all entities and indexes per data-model.md
- [ ] T025 [P] Repository interfaces in src/Application/Interfaces/Repositories/
- [ ] T026 [P] Repository implementations in src/Infrastructure/Repositories/
- [ ] T027 Infrastructure DependencyInjection.cs with EF Core registration

## 1.5: Application Layer (CQRS)
- [ ] T028 [P] User DTOs (CreateUserDto, UserResponseDto, LoginDto) in src/Application/DTOs/
- [ ] T029 [P] Task DTOs (CreateTaskDto, TaskResponseDto, UpdateTaskDto) in src/Application/DTOs/
- [ ] T030 [P] FluentValidation validators for all DTOs in src/Application/Validators/
- [ ] T031 [P] MediatR commands (CreateUserCommand, LoginCommand, CreateTaskCommand) in src/Application/Commands/
- [ ] T032 [P] MediatR queries (GetTasksQuery, GetUserQuery, GetDashboardQuery) in src/Application/Queries/
- [ ] T033 [P] Command handlers with business logic validation in src/Application/Handlers/Commands/
- [ ] T034 [P] Query handlers with data retrieval logic in src/Application/Handlers/Queries/
- [ ] T035 Application DependencyInjection.cs with MediatR and AutoMapper registration

## 1.6: API Layer
- [ ] T036 AuthController with register/login/refresh endpoints in src/Api/Controllers/AuthController.cs
- [ ] T037 TasksController with CRUD and assignment endpoints in src/Api/Controllers/TasksController.cs
- [ ] T038 UsersController with user management endpoints in src/Api/Controllers/UsersController.cs
- [ ] T039 JWT authentication configuration in src/Api/Extensions/AuthenticationExtensions.cs
- [ ] T040 Swagger configuration with JWT bearer in src/Api/Extensions/SwaggerExtensions.cs
- [ ] T041 CORS policy and security headers in src/Api/Extensions/SecurityExtensions.cs
- [ ] T042 API versioning setup in src/Api/Extensions/ApiVersioningExtensions.cs
- [ ] T043 Program.cs with all service registrations and Kestrel port configuration

---

# PHASE 2: TASK FLOW IMPLEMENTATION

## 2.1: Task State Machine & Business Rules
- [ ] T044 Task state machine service with workflow validation in src/Application/Services/TaskStateService.cs
- [ ] T045 Business rule validators for task transitions in src/Domain/Rules/TaskTransitionRules.cs
- [ ] T046 Task assignment service with role-based validation in src/Application/Services/TaskAssignmentService.cs

## 2.2: File Upload System
- [ ] T047 File upload constraints validator (≤50MB, 10 files, allowlist) in src/Application/Services/FileValidationService.cs
- [ ] T048 Attachment storage service with virus scanning integration in src/Infrastructure/Services/AttachmentStorageService.cs
- [ ] T049 File upload controller endpoint POST /api/v1/attachments in src/Api/Controllers/AttachmentsController.cs

## 2.3: Submission & Review System
- [ ] T050 TaskSubmission command handler with version control in src/Application/Handlers/Commands/SubmitTaskCommandHandler.cs
- [ ] T051 TaskReview command handler with approval/rejection logic in src/Application/Handlers/Commands/ReviewTaskCommandHandler.cs
- [ ] T052 Submission history preservation service in src/Application/Services/SubmissionHistoryService.cs

---

# PHASE 3: NOTIFICATIONS SYSTEM

## 3.1: Notification Infrastructure
- [ ] T053 Notification outbox pattern implementation in src/Infrastructure/Services/NotificationOutboxService.cs
- [ ] T054 Email provider service with SMTP configuration in src/Infrastructure/Services/EmailService.cs
- [ ] T055 In-app notification hub with SignalR in src/Api/Hubs/NotificationHub.cs

## 3.2: Notification Scheduling
- [ ] T056 Background worker for notification processing in src/Infrastructure/BackgroundServices/NotificationWorker.cs
- [ ] T057 Deadline reminder scheduler (1w/48h/24h) in src/Infrastructure/Services/DeadlineReminderService.cs
- [ ] T058 Retry mechanism with exponential backoff in src/Infrastructure/Services/NotificationRetryService.cs
- [ ] T059 Dead letter queue for failed notifications in src/Infrastructure/Services/DeadLetterQueueService.cs

---

# PHASE 4: REPORTING & ANALYTICS

## 4.1: KPI Calculation Engine
- [ ] T060 KPI query service (on-time %, lead time, overdue, throughput) in src/Application/Services/KpiCalculationService.cs
- [ ] T061 Dashboard data aggregation service in src/Application/Services/DashboardService.cs
- [ ] T062 Real-time dashboard updates with caching in src/Application/Services/DashboardCacheService.cs

## 4.2: Export Functionality
- [ ] T063 [P] CSV export service in src/Infrastructure/Services/CsvExportService.cs
- [ ] T064 [P] XLSX export service in src/Infrastructure/Services/ExcelExportService.cs
- [ ] T065 [P] PDF export service in src/Infrastructure/Services/PdfExportService.cs
- [ ] T066 Reports controller with export endpoints in src/Api/Controllers/ReportsController.cs

---

# PHASE 5: AUDIT & LOGGING

## 5.1: TaskLog Implementation
- [ ] T067 TaskLog middleware for automatic logging in src/Api/Middleware/AuditLoggingMiddleware.cs
- [ ] T068 Audit service with append-only operations in src/Application/Services/AuditService.cs
- [ ] T069 Log retention job with 365-day cleanup in src/Infrastructure/BackgroundServices/LogRetentionService.cs
- [ ] T070 Scoped audit access (Admin full, Manager team) in src/Application/Services/AuditAccessService.cs

## 5.2: System Monitoring
- [ ] T071 Health checks for database and external services in src/Api/Extensions/HealthCheckExtensions.cs
- [ ] T072 Serilog configuration with structured logging in src/Api/Extensions/LoggingExtensions.cs
- [ ] T073 Global exception middleware with error tracking in src/Api/Middleware/GlobalExceptionMiddleware.cs

---

# PHASE 6: FRONTEND IMPLEMENTATION (Flutter)

## 6.1: Project Setup & Architecture
- [ ] T074 Create Flutter project structure with Clean Architecture in mobile/
- [ ] T075 [P] Install core packages (GetX, Dio, Hive, AutoRoute) in mobile/pubspec.yaml
- [ ] T076 [P] Setup GetX routes and bindings structure in mobile/lib/app/
- [ ] T077 [P] Configure Dio HTTP client with interceptors in mobile/lib/core/network/

## 6.2: Authentication Flow
- [ ] T078 [P] Auth repository with token storage in mobile/lib/data/repositories/auth_repository.dart
- [ ] T079 [P] Login controller with state management in mobile/lib/presentation/controllers/auth_controller.dart
- [ ] T080 [P] Login/Register UI pages in mobile/lib/presentation/pages/auth/
- [ ] T081 JWT token refresh and logout handling in mobile/lib/core/services/token_service.dart

## 6.3: Task Management UI
- [ ] T082 [P] Task list controller with filtering in mobile/lib/presentation/controllers/task_list_controller.dart
- [ ] T083 [P] Task detail controller with state machine in mobile/lib/presentation/controllers/task_detail_controller.dart
- [ ] T084 [P] Task list UI with role-based actions in mobile/lib/presentation/pages/tasks/task_list_page.dart
- [ ] T085 [P] Task detail UI with status controls in mobile/lib/presentation/pages/tasks/task_detail_page.dart

## 6.4: Submission & Review UI
- [ ] T086 Submission UI with attachment upload in mobile/lib/presentation/pages/tasks/submission_page.dart
- [ ] T087 File picker with progress tracking in mobile/lib/presentation/widgets/file_picker_widget.dart
- [ ] T088 Review UI for managers with approve/reject in mobile/lib/presentation/pages/tasks/review_page.dart

## 6.5: Notifications & Dashboard
- [ ] T089 [P] Notifications center controller in mobile/lib/presentation/controllers/notifications_controller.dart
- [ ] T090 [P] Dashboard controller with KPI data in mobile/lib/presentation/controllers/dashboard_controller.dart
- [ ] T091 [P] Notifications UI with badge system in mobile/lib/presentation/pages/notifications/
- [ ] T092 [P] Dashboard UI with role-specific views in mobile/lib/presentation/pages/dashboard/

## 6.6: Offline Support
- [ ] T093 Hive local storage setup with entities in mobile/lib/data/datasources/local/
- [ ] T094 Sync queue service for offline operations in mobile/lib/core/services/sync_service.dart
- [ ] T095 Conflict resolution policy for data sync in mobile/lib/core/services/conflict_resolver.dart
- [ ] T096 Network connectivity monitoring in mobile/lib/core/services/connectivity_service.dart

---

# PHASE 7: TESTS & HARDENING

## 7.1: Backend Testing
- [ ] T097 [P] Unit tests for all domain entities in tests/UnitTests/Domain/
- [ ] T098 [P] Unit tests for business logic validators in tests/UnitTests/Application/Validators/
- [ ] T099 [P] Unit tests for CQRS handlers in tests/UnitTests/Application/Handlers/
- [ ] T100 [P] Integration tests with Testcontainers PostgreSQL in tests/IntegrationTests/
- [ ] T101 Performance tests for <200ms response time requirement in tests/PerformanceTests/

## 7.2: Frontend Testing
- [ ] T102 [P] Unit tests for GetX controllers in mobile/test/presentation/controllers/
- [ ] T103 [P] Widget tests for UI components in mobile/test/presentation/widgets/
- [ ] T104 [P] Integration tests for complete user flows in mobile/test/integration/
- [ ] T105 Network condition testing matrix (offline, slow, error states) in mobile/test/network/

## 7.3: Security & Performance
- [ ] T106 [P] Authentication/authorization security tests in tests/SecurityTests/
- [ ] T107 [P] File upload security validation tests in tests/SecurityTests/FileUploadTests.cs
- [ ] T108 [P] RBAC permission matrix validation in tests/SecurityTests/RbacTests.cs
- [ ] T109 Load testing with realistic user scenarios in tests/LoadTests/
- [ ] T110 End-to-end testing with quickstart.md scenarios validation

---

## Dependencies

### Phase Dependencies
- Phase 1 (T001-T043) must complete before Phase 2
- Contract tests (T006-T010) must complete and FAIL before implementation (T011-T043)
- Backend APIs (T036-T043) must complete before Frontend (T074-T096)
- Core functionality before Polish (T097-T110)

### Critical Dependencies
- T024 (migrations) blocks all API development
- T035 (Application DI) blocks T043 (Program.cs)
- T039 (JWT config) blocks T078 (Auth repository)
- T055 (SignalR hub) blocks T089 (Notifications controller)

### Parallel Execution Groups
```
# Phase 1.3 - Domain Entities (can run together):
T012 (User entity) + T013 (Task entity) + T014 (TaskAssignment)

# Phase 1.5 - Application DTOs (can run together):
T028 (User DTOs) + T029 (Task DTOs) + T030 (Validators)

# Phase 4.2 - Export Services (can run together):
T063 (CSV) + T064 (XLSX) + T065 (PDF)

# Phase 6.2 - Auth Components (can run together):
T078 (Auth repo) + T079 (Auth controller) + T080 (Auth UI)

# Phase 7.1 - Unit Tests (can run together):
T097 (Domain tests) + T098 (Validator tests) + T099 (Handler tests)
```

## Execution Examples

### Start Phase 1 Foundations:
```bash
# Launch setup tasks in parallel
Task: "Create .NET solution and 4-layer Clean Architecture structure per quickstart.md"
Task: "Install core packages (EF Core, MediatR, AutoMapper, FluentValidation, Serilog)"
Task: "Install auth packages (JWT Bearer, BCrypt) and API packages (Swagger, ApiVersioning)"
```

### TDD Contract Tests First:
```bash
# CRITICAL: These must fail before implementation
Task: "Contract test POST /api/v1/auth/register in tests/IntegrationTests/Controllers/AuthControllerTests.cs"
Task: "Contract test POST /api/v1/auth/login in tests/IntegrationTests/Controllers/AuthControllerTests.cs"
Task: "Contract test GET /api/v1/tasks in tests/IntegrationTests/Controllers/TasksControllerTests.cs"
```

### Domain Entities (after tests fail):
```bash
# Parallel entity creation
Task: "User entity with UserRole enum in src/Domain/Entities/User.cs"
Task: "Task entity with enums (TaskStatus, TaskPriority) in src/Domain/Entities/Task.cs"
Task: "TaskAssignment entity in src/Domain/Entities/TaskAssignment.cs"
```

---

**Total Tasks**: 110  
**Estimated Timeline**: 8-10 weeks (2-person team)  
**Critical Path**: Contract Tests → Domain → Infrastructure → Application → API → Frontend → Testing  
**Ready for Execution**: All functional requirements (FR-001 to FR-026) covered across 7 phases
