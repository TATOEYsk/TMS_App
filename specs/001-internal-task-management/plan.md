
# Implementation Plan: Internal Task Management System

**Branch**: `001-internal-task-management` | **Date**: September 30, 2025 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-internal-task-management/spec.md`

## Execution Flow (/plan command scope)
```
1. Load feature spec from Input path
   → If not found: ERROR "No feature spec at {path}"
2. Fill Technical Context (scan for NEEDS CLARIFICATION)
   → Detect Project Type from file system structure or context (web=frontend+backend, mobile=app+api)
   → Set Structure Decision based on project type
3. Fill the Constitution Check section based on the content of the constitution document.
4. Evaluate Constitution Check section below
   → If violations exist: Document in Complexity Tracking
   → If no justification possible: ERROR "Simplify approach first"
   → Update Progress Tracking: Initial Constitution Check
5. Execute Phase 0 → research.md
   → If NEEDS CLARIFICATION remain: ERROR "Resolve unknowns"
6. Execute Phase 1 → contracts, data-model.md, quickstart.md, agent-specific template file (e.g., `CLAUDE.md` for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot, `GEMINI.md` for Gemini CLI, `QWEN.md` for Qwen Code or `AGENTS.md` for opencode).
7. Re-evaluate Constitution Check section
   → If new violations: Refactor design, return to Phase 1
   → Update Progress Tracking: Post-Design Constitution Check
8. Plan Phase 2 → Describe task generation approach (DO NOT create tasks.md)
9. STOP - Ready for /tasks command
```

**IMPORTANT**: The /plan command STOPS at step 7. Phases 2-4 are executed by other commands:
- Phase 2: /tasks command creates tasks.md
- Phase 3-4: Implementation execution (manual or via tools)

## Summary
Internal Task Management System enabling single organization to manage tasks with role-based access (Admin/Manager/Staff), structured workflows (pending→in_progress→done→completed), file submissions with review process, automated notifications, comprehensive reporting with KPIs, and complete audit logging. Technical approach: .NET 8 Clean Architecture backend with EF Core + PostgreSQL, Flutter + GetX frontend with offline-first design, CQRS pattern for scalability, and comprehensive testing strategy.

## Technical Context
**Language/Version**: .NET 8 (backend), Flutter 3.x with Dart (frontend)  
**Primary Dependencies**: EF Core, PostgreSQL, MediatR, AutoMapper, FluentValidation, Serilog, JWT (backend), GetX, Dio, Hive (frontend)  
**Storage**: PostgreSQL for primary data, Hive for offline caching, file system for attachments (≤50MB, max 10 per submission)  
**Testing**: xUnit + Testcontainers (backend), Flutter Test + Integration Tests (frontend)  
**Target Platform**: Cross-platform mobile (iOS/Android) + Web API (Linux/Windows server)
**Project Type**: mobile - Flutter app with .NET API backend  
**Performance Goals**: <200ms API response time, 60fps UI, offline-first mobile experience  
**Constraints**: File uploads ≤50MB per file, max 10 files per submission, 1-year audit log retention  
**Scale/Scope**: Single organization (100-1000 users), 7 core modules, role-based access (3 roles)

**User-Provided Context**: Phase 1: Foundations with Domain model (User, Task, TaskAssignment, TaskSubmission, TaskReview, Attachment, Notification, TaskLog), Infrastructure (AppDbContext, migrations, repositories, Serilog, JWT, CORS, Health), Application (CQRS commands, DTOs, Validators, Policies). Phase 2: Task Flow with state machine + rules, file constraints, history preservation. Phase 3: Notifications with outbox pattern + background worker for email/in-app, scheduled reminders, retry+dead-letter. Phase 4: Reporting with KPI queries and exports. Phase 5: Audit with TaskLog append-only, retention policy. Phase 6: Frontend with routing, controllers, pages, offline storage, sync queue. Phase 7: Tests & hardening.

## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Transparency-First Compliance
- [x] All system actions logged to audit trail (FR-024, FR-025: TaskLog with 1-year retention)
- [x] User notifications defined for key events (FR-016, FR-017, FR-018: assignment, feedback, deadlines)
- [x] Dashboard visibility requirements specified (FR-020: role-specific dashboards with real-time data)
- [x] Traceability requirements documented (TaskLog captures user, action, entity, timestamp, context)

### Speed & Efficiency Compliance  
- [x] Performance requirements defined (<200ms API response, 60fps UI, dashboard refresh 60s)
- [x] User interaction friction points minimized (streamlined workflows FR-008 to FR-015)
- [x] Response time targets specified (<200ms p95 API, offline-first mobile for resilience)
- [x] Workflow optimization considered (automated notifications, batched updates, smart caching)

### Security-by-Design Compliance
- [x] RBAC implementation planned (Admin/Manager/Staff roles with distinct permissions)
- [x] JWT authentication requirements defined (secure session management, token refresh)
- [x] Data protection measures specified (email verification, secure password reset, encrypted storage)
- [x] File security constraints enforced (≤50MB per file, max 10 files, restricted formats, virus scanning)

### Measurability & Analytics Compliance
- [x] KPIs defined (on-time completion %, average lead time, overdue count, weekly throughput)
- [x] Export capabilities planned (CSV, XLSX, PDF reports with filters)
- [x] Structured logging implemented (Serilog for backend, comprehensive audit trail)
- [x] Metrics collection strategy defined (real-time KPI calculation, dashboard updates, export functionality)

### Clean Architecture Compliance
- [x] Backend: .NET 8 Clean Architecture layers planned (Api, Application, Domain, Infrastructure)
- [x] Database: EF Core + PostgreSQL integration (Code-First migrations, repository pattern)
- [x] CQRS + MediatR pattern usage confirmed (Commands/Queries separation, handlers)
- [x] Frontend: Flutter + GetX architecture planned (Clean Architecture, Constructor DI, immutable state)
- [x] Constructor DI via Bindings implemented (per-route bindings, interface-based dependencies)

## Project Structure

### Documentation (this feature)
```
specs/[###-feature]/
├── plan.md              # This file (/plan command output)
├── research.md          # Phase 0 output (/plan command)
├── data-model.md        # Phase 1 output (/plan command)
├── quickstart.md        # Phase 1 output (/plan command)
├── contracts/           # Phase 1 output (/plan command)
└── tasks.md             # Phase 2 output (/tasks command - NOT created by /plan)
```

### Source Code (repository root)
```
# Mobile + API Architecture
src/                                 # .NET 8 Backend
├── Api/                            # Presentation Layer (entry point)
│   ├── Controllers/                # REST API controllers
│   ├── Middleware/                 # Global error handling, logging
│   ├── Extensions/                 # Service configuration
│   └── appsettings.json           # Kestrel, ConnectionStrings, JWT config
├── Application/                    # Business Logic Layer
│   ├── DTOs/                      # Data Transfer Objects
│   ├── Commands/                  # CQRS Commands (CreateUser, AssignTask, etc.)
│   ├── Queries/                   # CQRS Queries (GetTasks, GetReports, etc.)
│   ├── Validators/                # FluentValidation rules
│   ├── Services/                  # Application services
│   └── Interfaces/                # Abstraction contracts
├── Domain/                        # Core Domain Layer
│   ├── Entities/                  # User, Task, TaskAssignment, etc.
│   ├── ValueObjects/              # Priority, Status enums
│   ├── Events/                    # Domain events
│   └── Exceptions/                # Business rule exceptions
└── Infrastructure/                # Data & External Services Layer
    ├── Data/                      # EF Core DbContext, configurations
    ├── Repositories/              # Repository implementations
    ├── Services/                  # Email, file storage services
    └── Migrations/                # EF Core database migrations

mobile/                            # Flutter Frontend
├── lib/
│   ├── app/
│   │   ├── bindings/              # GetX DI bindings per route
│   │   └── routes/                # Navigation routes, middlewares
│   ├── core/
│   │   ├── constants/             # App constants, endpoints
│   │   ├── network/               # Dio HTTP client, interceptors
│   │   └── services/              # Platform services (storage, auth)
│   ├── data/
│   │   ├── datasources/           # API and local data sources
│   │   ├── models/                # DTOs for API communication
│   │   └── repositories/          # Repository implementations
│   ├── domain/
│   │   ├── entities/              # Core business entities
│   │   ├── repositories/          # Repository abstractions
│   │   └── usecases/              # Business use cases
│   └── presentation/
│       ├── controllers/           # GetX controllers (state management)
│       ├── pages/                 # UI screens (Auth, Tasks, Dashboard)
│       └── widgets/               # Reusable UI components
└── test/                          # Flutter tests (unit, widget, integration)

tests/                             # .NET Backend Tests
├── UnitTests/                     # Domain & Application layer tests
├── IntegrationTests/              # API & Database integration tests
└── TestFixtures/                  # Shared test data and helpers
```

**Structure Decision**: Mobile + API architecture selected based on Flutter frontend requirement with .NET 8 backend. Backend follows Clean Architecture with 4-layer separation (Api, Application, Domain, Infrastructure). Frontend uses Flutter with GetX and Clean Architecture principles, featuring offline-first design with local caching and sync capabilities.

## Phase 0: Outline & Research
1. **Extract unknowns from Technical Context** above:
   - For each NEEDS CLARIFICATION → research task
   - For each dependency → best practices task
   - For each integration → patterns task

2. **Generate and dispatch research agents**:
   ```
   For each unknown in Technical Context:
     Task: "Research {unknown} for {feature context}"
   For each technology choice:
     Task: "Find best practices for {tech} in {domain}"
   ```

3. **Consolidate findings** in `research.md` using format:
   - Decision: [what was chosen]
   - Rationale: [why chosen]
   - Alternatives considered: [what else evaluated]

**Output**: research.md with all NEEDS CLARIFICATION resolved

## Phase 1: Design & Contracts
*Prerequisites: research.md complete*

1. **Extract entities from feature spec** → `data-model.md`:
   - Entity name, fields, relationships
   - Validation rules from requirements
   - State transitions if applicable

2. **Generate API contracts** from functional requirements:
   - For each user action → endpoint
   - Use standard REST/GraphQL patterns
   - Output OpenAPI/GraphQL schema to `/contracts/`

3. **Generate contract tests** from contracts:
   - One test file per endpoint
   - Assert request/response schemas
   - Tests must fail (no implementation yet)

4. **Extract test scenarios** from user stories:
   - Each story → integration test scenario
   - Quickstart test = story validation steps

5. **Update agent file incrementally** (O(1) operation):
   - Run `.specify/scripts/bash/update-agent-context.sh copilot`
     **IMPORTANT**: Execute it exactly as specified above. Do not add or remove any arguments.
   - If exists: Add only NEW tech from current plan
   - Preserve manual additions between markers
   - Update recent changes (keep last 3)
   - Keep under 150 lines for token efficiency
   - Output to repository root

**Output**: data-model.md, /contracts/*, failing tests, quickstart.md, agent-specific file

## Phase 2: Task Planning Approach
*This section describes what the /tasks command will do - DO NOT execute during /plan*

**Task Generation Strategy**:
- Load `.specify/templates/tasks-template.md` as base
- Generate tasks from Phase 1 design docs (contracts, data model, quickstart) following the 7-phase user-provided approach:

**Phase 1: Foundations Tasks**
- Domain entities implementation (User, Task, TaskAssignment, TaskSubmission, TaskReview, Attachment, Notification, TaskLog) [P]
- Infrastructure setup (AppDbContext, migrations, repositories) [P]
- Application layer (CQRS commands/queries, DTOs, validators) [P]
- API controllers with Serilog, JWT, CORS, Health checks [P]

**Phase 2: Task Flow Tasks**
- Task state machine implementation with business rules FR-008 to FR-015
- File upload constraints and validation (≤50MB, max 10 files)
- Submission history preservation and versioning

**Phase 3: Notifications Tasks**
- Outbox pattern implementation for reliable message delivery
- Background worker for email/in-app notifications
- Scheduled reminders (1w/48h/24h) with retry and dead-letter queue

**Phase 4: Reporting Tasks**  
- KPI calculation queries (on-time %, lead time, overdue count, throughput)
- Export functionality (CSV/XLSX/PDF) with filtering capabilities

**Phase 5: Audit Tasks**
- TaskLog append-only implementation with comprehensive tracking
- 365-day retention policy with automated cleanup
- Scoped access controls (Admin full, Manager team scope)

**Phase 6: Frontend Tasks**
- Flutter routing and GetX bindings setup
- Controllers with immutable state management
- Pages: Authentication, Tasks, Submit, Review, Dashboard, Settings
- Offline storage with Hive and sync queue implementation
- Error handling and retry mechanisms

**Phase 7: Tests & Hardening Tasks**
- Unit tests for all business logic and domain entities
- Integration tests with Testcontainers PostgreSQL
- Performance smoke tests and load testing
- Security validation and penetration testing basics

**Ordering Strategy**:
- TDD order: Contract tests → Entity tests → Implementation
- Dependency order: Domain → Infrastructure → Application → API → Frontend
- Phase-based progression following user's 7-phase plan
- Mark [P] for parallel execution within same layer

**Estimated Output**: 40-50 numbered, ordered tasks in tasks.md covering all 7 phases

**IMPORTANT**: This phase is executed by the /tasks command, NOT by /plan

## Phase 3+: Future Implementation
*These phases are beyond the scope of the /plan command*

**Phase 3**: Task execution (/tasks command creates tasks.md)  
**Phase 4**: Implementation (execute tasks.md following constitutional principles)  
**Phase 5**: Validation (run tests, execute quickstart.md, performance validation)

## Complexity Tracking
*Fill ONLY if Constitution Check has violations that must be justified*

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |


## Progress Tracking
*This checklist is updated during execution flow*

**Phase Status**:
- [x] Phase 0: Research complete (/plan command)
- [x] Phase 1: Design complete (/plan command)
- [x] Phase 2: Task planning complete (/plan command - describe approach only)
- [ ] Phase 3: Tasks generated (/tasks command)
- [ ] Phase 4: Implementation complete
- [ ] Phase 5: Validation passed

**Gate Status**:
- [x] Initial Constitution Check: PASS
- [x] Post-Design Constitution Check: PASS
- [x] All NEEDS CLARIFICATION resolved
- [ ] Complexity deviations documented

---
*Based on Constitution v2.1.1 - See `/memory/constitution.md`*
