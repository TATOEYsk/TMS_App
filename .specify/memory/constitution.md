<!--
Sync Impact Report:
Version change: Template → 1.0.0
List of modified principles: All template placeholders filled
Added sections: Technical Architecture Principles, Security & Audit Requirements
Removed sections: None
Templates requiring updates:
  ✅ Updated constitution template with concrete values
  ⚠ Pending: plan-template.md, spec-template.md, tasks-template.md require alignment review
Follow-up TODOs: None
-->

# TMS App Constitution

## Core Principles

### I. Transparency-First
Every system action must be traceable and visible to appropriate stakeholders. All task movements, user actions, and system changes are logged with detailed audit trails. Users receive clear notifications about task assignments, status changes, and deadlines. Reports and dashboards provide real-time visibility into team performance and system health.

**Rationale**: Transparency builds trust and enables informed decision-making across all organizational levels.

### II. Speed & Efficiency
System must minimize time-to-value for all user interactions. Task workflows are streamlined to reduce friction. Data processing and user interface responses must be optimized for performance. Automated notifications prevent delays in communication.

**Rationale**: Fast operations improve productivity and user satisfaction while reducing administrative overhead.

### III. Security-by-Design
All user data, file attachments, and system communications must be secured. Role-based access control (RBAC) enforces strict permission boundaries. Authentication via JWT with secure session management. All sensitive operations require appropriate authorization levels.

**Rationale**: Security protects organizational assets and ensures compliance with data protection requirements.

### IV. Measurability & Analytics
Every feature must contribute to measurable business outcomes. Key Performance Indicators (KPIs) track on-time delivery, lead times, and throughput. All metrics are exportable and reportable. System behavior is observable through structured logging.

**Rationale**: Data-driven decisions improve system effectiveness and identify optimization opportunities.

### V. Clean Architecture Compliance
Backend follows .NET 8 Clean Architecture with clear layer separation: Domain (entities, business rules), Application (use cases, CQRS), Infrastructure (EF Core, PostgreSQL), and API (presentation). Frontend uses Flutter with GetX, Domain-Driven Design, Constructor DI, and immutable state management.

**Rationale**: Clean architecture ensures maintainability, testability, and scalability as the system evolves.

## Technical Architecture Principles

### Backend Standards
- .NET 8 with Clean Architecture (4-layer separation)
- Entity Framework Core with PostgreSQL for data persistence
- CQRS pattern with MediatR for command/query separation
- Structured logging with Serilog for observability
- JWT authentication with role-based authorization
- API versioning and comprehensive Swagger documentation

### Frontend Standards
- Flutter with GetX state management
- Domain-Driven Design with clear layer boundaries
- Constructor Dependency Injection via Bindings
- Immutable state objects as single source of truth
- Reactive UI updates with Obx/GetBuilder
- Offline-first design with smart caching

### Data Management
- Single-tenant architecture
- File attachment constraints: ≤50MB per file, maximum 10 files
- Audit log retention: 1 year minimum
- Database migrations managed through EF Core
- Backup and recovery procedures documented

## Security & Audit Requirements

### Access Control
- Three-tier role system: Admin, Manager, Staff
- Principle of least privilege enforcement
- User lifecycle management with secure deactivation
- Email verification for new accounts
- Secure password reset workflows

### Audit & Compliance
- All task operations logged to TaskLog entity
- User actions traceable with timestamps and context
- Log retention policy: 1 year minimum
- Regular security reviews and vulnerability assessments
- Data protection compliance measures

### File Security
- Restricted file formats for attachments
- Virus scanning for uploaded files
- Secure file storage with access controls
- File size and quantity limitations enforced

## Governance

This constitution supersedes all other development practices and design decisions. All feature implementations must demonstrate compliance with these principles during design review.

Amendments require:
1. Documentation of proposed changes with rationale
2. Impact assessment on existing features
3. Team approval through formal review process
4. Migration plan for affected components

Constitution compliance is verified at every:
- Feature specification review
- Implementation plan approval
- Code review checkpoint
- Production deployment gate

Use `.github/instructions/api-instruction.instructions.md` and `.github/instructions/flutter_default.instructions.md` for detailed technical implementation guidance.

**Version**: 1.0.0 | **Ratified**: 2025-09-30 | **Last Amended**: 2025-09-30