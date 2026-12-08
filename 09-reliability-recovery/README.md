# Task 09 – Reliability & Recovery

## Overview
This task validates the reliability and recovery capabilities of the EduLearn application deployed on Kubernetes.

## 1. Failure Simulation and Recovery
- Simulated an API pod failure by deleting one running pod.
- Kubernetes automatically created a replacement pod.
- The replacement pod reached Running status with 1/1 containers ready.
- The API endpoint `/courses` was verified and returned HTTP 200.

## 2. Database Backup
- PostgreSQL database: `edulearn`
- Backup format: PostgreSQL custom archive (`pg_dump -Fc`)
- Backup file: `edulearn-backup.dump`
- Backup archive was validated using `pg_restore --list`.
- SHA256 checksums of the backup file in the pod and the local Windows copy matched.

## 3. Database Restore
- Created a separate test database: `edulearn_restore_test`.
- Restored the backup into the test database using `pg_restore`.
- Verified that the following tables were restored:
  - students
  - courses
  - enrollments
- Compared row counts between the original and restored databases. Both contained zero rows in all three tables at the time of backup.

## 4. Recovery Observations
- API pod replacement was observed approximately 22 seconds after deletion. This is an observation, not a formally measured RTO.
- RPO was not formally measured through a data-loss simulation.
- The backup and restore test confirmed that the database schema could be recovered from the backup archive.

## 5. Final System Status
The API pods and PostgreSQL pod were confirmed Running after the tests.

## 6. Evidence
Screenshots are available in the `evidence/` directory.

| File | Description |
|---|---|
| 09-01-before-failure-test.png | API pods before failure simulation |
| 09-02-after-recovery.png | Kubernetes pod recovery |
| 09-03-api-recovery-verification.png | API endpoint verification |
| 09-04-database-backup.png | Database backup |
| 09-05-backup-integrity-check.png | Backup integrity validation |
| 09-06-database-restore-verification.png | Restored database tables |
| 09-07-backup-restore-data-comparison.png | Original and restored row-count comparison |

## Notes
The database backup file is kept locally and is not included in this repository because it may contain database information.
