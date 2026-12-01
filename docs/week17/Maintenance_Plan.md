# Week 17 - Maintenance Plan

## Student Feedback Routing System

### 1. Purpose

This maintenance plan defines the procedures
required to maintain the Student Feedback
Routing System after development and testing.

The system consists of:
- Flutter Web frontend
- Laravel PHP backend
- MySQL database

### 2. Maintenance Objectives

- Maintain application availability
- Protect student and staff information
- Preserve feedback records
- Maintain accurate automatic routing
- Resolve reported defects
- Keep dependencies updated
- Support backup and recovery

### 3. Preventive Maintenance

Activities:
- Review Laravel application logs
- Monitor PHP and database errors
- Check available disk space
- Review authentication failures
- Verify feedback routing operations
- Review outdated dependencies
- Check database backup completion

Recommended frequency:
Weekly or according to operational needs.

### 4. Corrective Maintenance

When an issue occurs:

1. Record the issue and affected feature.
2. Reproduce the problem safely.
3. Review application and server logs.
4. Identify the root cause.
5. Apply the correction in a Git branch.
6. Run automated regression tests.
7. Verify the affected workflow.
8. Deploy only after successful validation.

The Week 17 authentication redirect issue is
an example of corrective maintenance.

### 5. Adaptive Maintenance

Potential activities:
- Update Flutter and Dart dependencies
- Update Laravel and PHP dependencies
- Adjust database configuration
- Update browser compatibility
- Modify deployment environment settings

Changes should be tested before production use.

### 6. Perfective Maintenance

Possible improvements:
- Improve login error messages
- Enhance feedback search and filtering
- Improve feedback status visibility
- Add administrative monitoring tools
- Expand reporting capabilities
- Improve user interface responsiveness

These are proposed improvements and are not
claimed as completed functionality.

### 7. Database Backup Plan

Recommended approach:
- Create regular MySQL backups
- Store backups securely outside the web root
- Restrict access to backup files
- Maintain multiple recovery copies
- Periodically test restoration

Backups must not be committed to public GitHub.

The database restoration procedure has not
yet been fully rehearsed.

### 8. Security Maintenance

Maintain:
- Secure password hashing
- HTTPS in production
- Laravel Sanctum token protection
- Role-based authorization
- Office-based feedback restrictions
- Login rate limiting
- Secure environment variables
- Restricted database access

Production CORS configuration should allow
only approved frontend origins.

### 9. Monitoring and Incident Response

Monitor:
- Laravel errors
- Authentication failures
- API response errors
- Database availability
- Failed feedback routing
- Application availability

For incidents:
1. Identify the affected service.
2. Preserve relevant diagnostic logs.
3. Assess impact on feedback records.
4. Apply a tested correction.
5. Verify normal operation.
6. Document the incident and outcome.

### 10. Deployment and Rollback

Recommended deployment process:

1. Create a dedicated development branch.
2. Implement and test changes locally.
3. Run backend and frontend tests.
4. Review database migrations.
5. Back up the production database.
6. Deploy approved changes.
7. Perform smoke testing.
8. Monitor for errors.

Rollback:
- Restore the previous validated application
  version when necessary.
- Restore database backups only when justified
  and after evaluating data-loss risks.

### 11. Responsibilities

Developer:
- Maintain application source code
- Fix defects
- Perform regression testing
- Update documentation

System Administrator:
- Maintain hosting environment
- Monitor backups and availability
- Manage deployment configuration

Authorized Staff:
- Report operational problems
- Verify routing behavior
- Report incorrect feedback assignments

These responsibilities are recommended and
must be confirmed by the actual organization.

### 12. Current Maintenance Status

Week 17 verified:
- Local Laravel and MySQL connectivity
- Student authentication
- Feedback submission
- Automatic routing
- Feedback persistence
- Feedback history retrieval
- Feedback status tracking
- Staff office access restrictions
- 27 passing Laravel automated tests

Pending:
- Public production deployment
- Production HTTPS verification
- Production database backup validation
- Full recovery rehearsal
- Formal external acceptance

### 13. Conclusion

The system successfully supports the tested
local student and staff workflows.

Continued preventive, corrective, adaptive,
and perfective maintenance is recommended.

Production readiness remains conditional
until deployment and recovery verification
have been completed.
