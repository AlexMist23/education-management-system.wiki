# Database Schema

## Core Entities

### User Management
- `users`: Core user information with authentication details
- `accounts`: OAuth provider accounts
- `sessions`: User session management
- `verification_token`: Email verification management

### Role-Based Access Control (RBAC)
- `role`: Definition of system roles
- `permission`: Available system permissions
- `user_roles`: User-role assignments
- `role_permissions`: Role-permission mappings

### Academic Structure
- `academic_year`: School year definitions
- `class_level`: Grade/class levels
- `subject`: Academic subjects
- `course`: Course instances
- `teacher`: Teacher information
- `teacher_subjects`: Teacher-subject assignments

### Academic Operations
- `lecture`: Individual class sessions
- `schedule`: Course timing and scheduling
- `attendance`: Student attendance tracking
- `enrollment`: Student course enrollments
- `academic_performance`: Student grades and scores

## Key Relationships
- User-Role: Many-to-many through `user_roles`
- Role-Permission: Many-to-many through `role_permissions`
- Teacher-Subject: Many-to-many through `teacher_subjects`
- Course-Schedule: One-to-many
- Student-Course: Many-to-many through `enrollment`
- Student-Attendance: One-to-many
- Course-Academic Performance: One-to-many

For detailed schema information, refer to the `schema.prisma` file in the project repository.