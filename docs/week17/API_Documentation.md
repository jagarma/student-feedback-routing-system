# Week 17 - API Documentation

## Student Feedback Routing System

Backend: Laravel 12
Frontend: Flutter Web
Database: MySQL
Authentication: Laravel Sanctum

## Local Development

Backend URL:
http://127.0.0.1:8000

API Base URL:
http://127.0.0.1:8000/api

Production API address must be configured separately.

## Authentication

Protected endpoints require:

Authorization: Bearer <token>
Accept: application/json

Successful login provides a token valid for 8 hours.

The application supports student and staff roles.

## API Endpoints

### 1. POST /api/login

Purpose:
Authenticate a registered user.

Request fields:
- email: required, valid email, maximum 255 characters
- password: required, string

Successful response:
HTTP 200

Response includes:
- message
- token
- token_type
- expires_in
- user details

Possible errors:
- HTTP 422: invalid credentials or validation
- HTTP 429: excessive login attempts

### 2. GET /api/me

Authentication: Required

Purpose:
Retrieve the authenticated user's information.

Successful response:
HTTP 200

Unauthenticated response:
HTTP 401

### 3. POST /api/logout

Authentication: Required

Purpose:
Revoke the current API token.

Successful response:
HTTP 200

### 4. GET /api/user

Authentication: Required

Purpose:
Retrieve the authenticated user.

Successful response:
HTTP 200

### 5. GET /api/feedback

Authentication: Required

Purpose:
Retrieve feedback accessible to the authenticated user.

Student:
Only feedback belonging to their account.

Staff:
Only feedback assigned to their office.

Successful response:
HTTP 200

Unauthorized response:
HTTP 403 where access is not permitted.

### 6. POST /api/feedback

Authentication: Required
Required role: Student

Request fields:
- title: required string, maximum 255 characters
- category: Academic, Facilities, Student Services, Others
- description: required string, maximum 5000 characters

Successful response:
HTTP 201

New records initially have Pending status.

The authenticated user's identity is used to
associate the feedback with the submitting student.

Automatic routing assigns the appropriate office.
If routing fails, the record remains saved and
requires manual review.

Response includes:
- message
- feedback
- routing_success

Possible errors:
- HTTP 401: unauthenticated
- HTTP 403: account is not a student
- HTTP 422: validation failed

### 7. GET /api/feedback/{feedback}

Authentication: Required

Purpose:
Retrieve one feedback record.

Student:
May access only their own feedback.

Staff:
May access feedback assigned to their office.

Successful response:
HTTP 200

Inaccessible feedback:
HTTP 404

## Validated Week 17 Results

- Laravel database connection verified
- Existing MySQL records retrieved
- Student login successful
- Student feedback submission successful
- Feedback ID 18 saved in MySQL
- Academic feedback routed to Academic Affairs Office
- Student feedback history verified
- Feedback status tracking verified
- Academic staff access verified
- Facilities office filtering verified
- 27 Laravel automated tests passed
- 174 assertions passed

These results cover the tested local environment.
They are not a production deployment certification.

## Security Notes

- Do not commit .env files or credentials.
- Do not publish API tokens.
- Use HTTPS for production.
- Review and restrict production CORS origins.
- Configure production database credentials securely.
- Keep authentication and authorization checks enabled.
- Configure Flutter API_BASE_URL for deployment.

## Deployment Note

GitHub stores source code but does not automatically
host the Flutter application, Laravel backend, or MySQL.

The school presentation requires either a working
hosted deployment or a configured local environment.
