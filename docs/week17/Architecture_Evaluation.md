# Week 17 - Architecture Evaluation

## Student Feedback Routing System

### 1. Architecture Overview

The Student Feedback Routing System uses a
three-tier architecture consisting of:

1. Flutter Web frontend
2. Laravel PHP backend
3. MySQL relational database

The frontend communicates with Laravel through
HTTP REST API requests. Laravel processes
authentication, authorization, feedback submission,
automatic routing, and database operations.

### 2. Frontend Architecture

Technology: Flutter Web

Responsibilities:
- User login interface
- Student feedback submission
- Student feedback history
- Feedback status tracking
- Staff feedback monitoring

The frontend uses an API base URL that can be
configured at build time through API_BASE_URL.

Advantages:
- Reusable interface components
- Browser-based accessibility
- Separation of user interface and business logic

Limitation:
- Requires access to a running backend API
- Browser sessions depend on application state
- Production deployment requires a reachable API URL

### 3. Backend Architecture

Technology: Laravel 12

Responsibilities:
- Validate requests
- Authenticate users through Laravel Sanctum
- Enforce role-based access
- Restrict staff access by assigned office
- Store student feedback
- Route feedback to the appropriate office
- Handle routing failures

Advantages:
- Centralized validation and authorization
- Organized API controllers
- Support for automated tests
- Separation of routing logic into services

Limitations:
- Requires PHP runtime and configured dependencies
- Requires a database connection
- Production security configuration must be reviewed

### 4. Database Architecture

Technology: MySQL

The database stores:
- Registered users
- Roles and assigned offices
- Feedback submissions
- Feedback routing information
- Automation logs
- Feedback notifications

Student feedback records are associated with
the submitting user account.

Staff access is restricted to feedback assigned
to the staff member's office.

### 5. Authentication and Security

The system uses:
- Password hashing
- Laravel Sanctum bearer tokens
- API authentication middleware
- Role-based authorization
- Office-based access restrictions
- Login throttling
- Token expiration

Unauthenticated API requests return HTTP 401.

### 6. Architecture Alternatives

Alternative A: Traditional PHP pages

Advantages:
- Simpler server-side rendering
- Fewer separately deployed components

Disadvantages:
- Less separation between Flutter interface
  and backend business logic

Alternative B: Flutter with Firebase

Advantages:
- Managed authentication and cloud services

Disadvantages:
- Different backend architecture
- Additional provider dependency
- Migration of current Laravel functionality required

Chosen approach:
Flutter Web + Laravel + MySQL.

Reason:
Preserves the existing application structure and
supports independently maintained frontend,
backend, and database components.

### 7. Verified Integration Results

Week 17 testing confirmed:
- Flutter student login
- Feedback submission
- Laravel automatic routing
- MySQL record persistence
- Student feedback retrieval
- Feedback status tracking
- Academic staff feedback access
- Facilities office filtering

Feedback ID 18 was saved successfully.

The database feedback count increased from
17 to 18 following the test submission.

### 8. Remaining Limitations

- Production hosting has not been verified.
- Public HTTPS deployment has not been tested.
- Full production load testing remains pending.
- Database restoration rehearsal remains pending.
- Formal external user acceptance is not yet recorded.

### 9. Evaluation Conclusion

The existing architecture successfully supports
the tested local student and staff workflows.

Local functional integration is verified.

Production deployment readiness remains conditional
until hosting, security configuration, and
deployment validation are completed.
