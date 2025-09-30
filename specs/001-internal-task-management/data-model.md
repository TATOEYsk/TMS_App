# Data Model: Internal Task Management System

**Date**: September 30, 2025  
**Feature**: Internal Task Management System  
**Phase**: 1 - Data Model Design

## Core Entities Overview

The system is built around 8 core entities that support role-based task management, submission/review workflows, notifications, and comprehensive audit logging.

## Entity Definitions

### 1. User
**Purpose**: Represents system users with role-based access control
**Business Rules**:
- Email must be unique and verified before first login
- Only Admin users can create/deactivate other users
- Deactivated users cannot login but their task history is preserved

```csharp
public class User : BaseEntity
{
    public string Name { get; set; }
    public string Email { get; set; }
    public string PasswordHash { get; set; }
    public UserRole Role { get; set; }
    public bool IsEmailVerified { get; set; }
    public string? EmailVerificationToken { get; set; }
    public string? PasswordResetToken { get; set; }
    public DateTime? PasswordResetExpires { get; set; }
    public bool IsActive { get; set; }
    public DateTime? DeactivatedAt { get; set; }
    public string? DeactivatedBy { get; set; }
    public DateTime? LastLoginAt { get; set; }
    
    // Navigation Properties
    public ICollection<Task> CreatedTasks { get; set; }
    public ICollection<TaskAssignment> TaskAssignments { get; set; }
    public ICollection<TaskReview> TaskReviews { get; set; }
    public ICollection<Notification> Notifications { get; set; }
}

public enum UserRole
{
    Staff = 1,
    Manager = 2,
    Admin = 3
}
```

### 2. Task
**Purpose**: Represents work items with workflow state management
**Business Rules**:
- Only creators (Manager/Admin) can assign tasks initially
- Tasks follow strict workflow: pending → in_progress → done → completed
- Tasks can be cancelled from any state
- Deadline alerts sent at 1 week, 48h, and 24h before due date

```csharp
public class Task : BaseEntity
{
    public string Title { get; set; }
    public string Description { get; set; }
    public TaskPriority Priority { get; set; }
    public DateTime Deadline { get; set; }
    public TaskStatus Status { get; set; }
    public int CreatedBy { get; set; }
    public bool IsOverdue { get; set; }
    public DateTime? CompletedAt { get; set; }
    public DateTime? CancelledAt { get; set; }
    public string? CancellationReason { get; set; }
    
    // Navigation Properties
    public User Creator { get; set; }
    public ICollection<TaskAssignment> Assignments { get; set; }
    public ICollection<TaskSubmission> Submissions { get; set; }
    public ICollection<TaskReview> Reviews { get; set; }
    public ICollection<TaskLog> AuditLogs { get; set; }
}

public enum TaskStatus
{
    Pending = 1,
    InProgress = 2,
    Done = 3,
    Completed = 4,
    Cancelled = 5
}

public enum TaskPriority
{
    Low = 1,
    Medium = 2,
    High = 3,
    Urgent = 4
}
```

### 3. TaskAssignment
**Purpose**: Links tasks to assigned users with assignment tracking
**Business Rules**:
- Tasks can be assigned to multiple users (collaborative work)
- Only assigned users can move task from pending to in_progress
- Assignment history is preserved for audit purposes

```csharp
public class TaskAssignment : BaseEntity
{
    public int TaskId { get; set; }
    public int UserId { get; set; }
    public DateTime AssignedAt { get; set; }
    public int AssignedBy { get; set; }
    public bool IsActive { get; set; }
    public DateTime? RemovedAt { get; set; }
    public int? RemovedBy { get; set; }
    public string? RemovalReason { get; set; }
    
    // Navigation Properties
    public Task Task { get; set; }
    public User User { get; set; }
    public User Assigner { get; set; }
    public User? Remover { get; set; }
}
```

### 4. TaskSubmission
**Purpose**: Contains work submissions with attachments and version history
**Business Rules**:
- Only assigned users can submit work (task status: done)
- Multiple submissions allowed (version history)
- File constraints: ≤50MB per file, max 10 files per submission
- Submission history preserved for audit trail

```csharp
public class TaskSubmission : BaseEntity
{
    public int TaskId { get; set; }
    public int SubmittedBy { get; set; }
    public string Comments { get; set; }
    public DateTime SubmittedAt { get; set; }
    public int Version { get; set; }
    public bool IsLatest { get; set; }
    
    // Navigation Properties
    public Task Task { get; set; }
    public User Submitter { get; set; }
    public ICollection<Attachment> Attachments { get; set; }
}
```

### 5. TaskReview
**Purpose**: Records manager/admin review decisions with feedback
**Business Rules**:
- Only Manager/Admin can review done tasks
- Approved tasks move to completed status
- Rejected tasks return to in_progress with feedback
- First review decision is final (no re-review)

```csharp
public class TaskReview : BaseEntity
{
    public int TaskId { get; set; }
    public int TaskSubmissionId { get; set; }
    public int ReviewedBy { get; set; }
    public ReviewDecision Decision { get; set; }
    public string? Comments { get; set; }
    public DateTime ReviewedAt { get; set; }
    
    // Navigation Properties
    public Task Task { get; set; }
    public TaskSubmission TaskSubmission { get; set; }
    public User Reviewer { get; set; }
}

public enum ReviewDecision
{
    Approved = 1,
    Rejected = 2
}
```

### 6. Attachment
**Purpose**: File metadata with security constraints and validation
**Business Rules**:
- File size limit: ≤50MB per file
- Maximum 10 files per submission
- Restricted file formats (configurable whitelist)
- Virus scanning before storage
- Secure file access with authorization

```csharp
public class Attachment : BaseEntity
{
    public int TaskSubmissionId { get; set; }
    public string FileName { get; set; }
    public string OriginalFileName { get; set; }
    public string FilePath { get; set; }
    public string ContentType { get; set; }
    public long FileSize { get; set; }
    public string FileHash { get; set; }
    public int UploadedBy { get; set; }
    public DateTime UploadedAt { get; set; }
    public bool IsVirusScanned { get; set; }
    public bool IsVirusClean { get; set; }
    public string? VirusScanResult { get; set; }
    
    // Navigation Properties
    public TaskSubmission TaskSubmission { get; set; }
    public User Uploader { get; set; }
}
```

### 7. Notification
**Purpose**: Manages email and in-app notifications with delivery tracking
**Business Rules**:
- Notifications sent for: assignment, feedback, deadline alerts
- Deadline reminders: 1 week, 48h, 24h before due date
- Retry mechanism for failed deliveries
- Dead letter queue for persistent failures

```csharp
public class Notification : BaseEntity
{
    public int UserId { get; set; }
    public NotificationType Type { get; set; }
    public string Subject { get; set; }
    public string Message { get; set; }
    public string? RelatedEntityType { get; set; }
    public int? RelatedEntityId { get; set; }
    public NotificationChannel Channel { get; set; }
    public NotificationStatus Status { get; set; }
    public DateTime ScheduledAt { get; set; }
    public DateTime? SentAt { get; set; }
    public int RetryCount { get; set; }
    public string? ErrorMessage { get; set; }
    public DateTime? NextRetryAt { get; set; }
    
    // Navigation Properties
    public User User { get; set; }
}

public enum NotificationType
{
    TaskAssigned = 1,
    TaskFeedback = 2,
    DeadlineReminder = 3,
    TaskCompleted = 4,
    TaskCancelled = 5
}

public enum NotificationChannel
{
    Email = 1,
    InApp = 2,
    Both = 3
}

public enum NotificationStatus
{
    Pending = 1,
    Sent = 2,
    Failed = 3,
    DeadLetter = 4
}
```

### 8. TaskLog
**Purpose**: Comprehensive audit trail for all task-related operations
**Business Rules**:
- Append-only logging (no updates/deletes)
- 1-year retention policy with automated cleanup
- Admin: full access, Manager: team scope only
- Captures all significant task lifecycle events

```csharp
public class TaskLog : BaseEntity
{
    public int TaskId { get; set; }
    public int UserId { get; set; }
    public LogAction Action { get; set; }
    public string EntityType { get; set; }
    public int? EntityId { get; set; }
    public string? OldValues { get; set; }  // JSON
    public string? NewValues { get; set; }  // JSON
    public string? AdditionalContext { get; set; }  // JSON
    public DateTime LoggedAt { get; set; }
    public string IpAddress { get; set; }
    public string UserAgent { get; set; }
    
    // Navigation Properties
    public Task Task { get; set; }
    public User User { get; set; }
}

public enum LogAction
{
    Created = 1,
    Assigned = 2,
    StatusChanged = 3,
    Submitted = 4,
    Reviewed = 5,
    Cancelled = 6,
    ReassignedUser = 7,
    DeadlineChanged = 8,
    PriorityChanged = 9
}
```

### Base Entity
**Purpose**: Common properties for all entities
```csharp
public abstract class BaseEntity
{
    public int Id { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
}
```

## Entity Relationships

### Primary Relationships
1. **User → Task**: One-to-Many (Creator relationship)
2. **User ↔ Task**: Many-to-Many via TaskAssignment (Assignment relationship)
3. **Task → TaskSubmission**: One-to-Many (Submission history)
4. **TaskSubmission → Attachment**: One-to-Many (File attachments)
5. **Task → TaskReview**: One-to-Many (Review history)
6. **User → TaskReview**: One-to-Many (Reviewer relationship)
7. **User → Notification**: One-to-Many (Recipient relationship)
8. **Task → TaskLog**: One-to-Many (Audit trail)

### Key Constraints
- **Email Uniqueness**: User.Email must be unique across system
- **File Size**: Attachment.FileSize ≤ 52,428,800 bytes (50MB)
- **File Count**: Max 10 Attachments per TaskSubmission
- **Status Workflow**: Task.Status follows defined state machine
- **Role Hierarchy**: Admin > Manager > Staff for permissions
- **Audit Retention**: TaskLog records auto-deleted after 365 days

## Database Indexes

### Performance Indexes
```sql
-- User lookups
CREATE INDEX IX_Users_Email ON Users(Email);
CREATE INDEX IX_Users_Role_IsActive ON Users(Role, IsActive);

-- Task queries
CREATE INDEX IX_Tasks_Status_Deadline ON Tasks(Status, Deadline);
CREATE INDEX IX_Tasks_CreatedBy_Status ON Tasks(CreatedBy, Status);
CREATE INDEX IX_Tasks_Priority_Status ON Tasks(Priority, Status);

-- Assignment lookups
CREATE INDEX IX_TaskAssignments_UserId_IsActive ON TaskAssignments(UserId, IsActive);
CREATE INDEX IX_TaskAssignments_TaskId_IsActive ON TaskAssignments(TaskId, IsActive);

-- Notification processing
CREATE INDEX IX_Notifications_Status_ScheduledAt ON Notifications(Status, ScheduledAt);
CREATE INDEX IX_Notifications_UserId_Status ON Notifications(UserId, Status);

-- Audit queries
CREATE INDEX IX_TaskLogs_TaskId_LoggedAt ON TaskLogs(TaskId, LoggedAt);
CREATE INDEX IX_TaskLogs_UserId_LoggedAt ON TaskLogs(UserId, LoggedAt);
CREATE INDEX IX_TaskLogs_LoggedAt ON TaskLogs(LoggedAt); -- For retention cleanup
```

## Validation Rules

### Domain Validation
- **User.Email**: Valid email format, max 255 characters
- **User.Name**: Required, max 100 characters
- **Task.Title**: Required, max 200 characters
- **Task.Description**: Required, max 2000 characters
- **Attachment.FileSize**: Must be ≤ 50MB
- **TaskSubmission**: Max 10 attachments per submission

### Business Rule Validation
- **Task Status Transitions**: Only valid state changes allowed
- **User Role Permissions**: Operations validated against user role
- **Assignment Validation**: Only active users can be assigned tasks
- **Review Authorization**: Only Manager/Admin can review tasks
- **File Format Validation**: Only allowed file types accepted

## Data Migration Strategy

### Phase 1: Core Structure
1. User management with authentication
2. Basic task creation and assignment
3. Simple status workflow
4. Audit logging foundation

### Phase 2: Enhanced Features
1. File attachment system
2. Submission and review workflow
3. Notification system
4. Reporting capabilities

### Phase 3: Advanced Features
1. Performance optimizations
2. Advanced reporting and analytics
3. Data retention policies
4. System monitoring enhancements

This data model supports all functional requirements (FR-001 to FR-026) and provides a solid foundation for the 7-phase implementation plan.
