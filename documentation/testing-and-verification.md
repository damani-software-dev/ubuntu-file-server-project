# Testing and Verification

## 1. Overview

Testing was performed to verify that the Ubuntu file server and its access controls behaved according to the project requirements.

The tests covered Linux user permissions, departmental directory access, Samba connectivity, remote administration, and backup integrity.

## 2. User and Group Verification

| Test | Expected Result | Result |
|---|---|---|
| Verify employee accounts | Accounts exist | Passed |
| Check department group membership | Users belong to their assigned groups | Passed |
| Check shared group membership | Employees have Shared group membership | Passed |
| Verify IT technician privileges | No unrestricted sudo access | Passed |

## 3. Departmental Access Tests

| Test | Expected Result | Result |
|---|---|---|
| Finance user accesses Finance directory | Access allowed | Passed |
| HR user accesses HR directory | Access allowed | Passed |
| Operations user accesses Operations directory | Access allowed | Passed |
| Finance user accesses HR directory | Access denied | Passed |
| Operations user accesses Finance directory | Access denied | Passed |
| Operations user accesses HR directory | Access denied | Passed |

## 4. File and Directory Permission Tests

| Test | Expected Result | Result |
|---|---|---|
| Create file in department directory | File creation succeeds | Passed |
| Verify inherited department group | New file inherits department group | Passed |
| Access Shared directory | Authorized users can access it | Passed |
| Create content in Shared directory | Authorized users can create content | Passed |
| Test sticky bit protection | Users cannot delete other users' files | Verified in Linux lab |

## 5. Samba Connectivity Tests

The Samba shares were accessed from a macOS client using Finder.

| Test | Expected Result | Result |
|---|---|---|
| Connect to IT share as `dam-lab` | Connection succeeds | Passed |
| Connect to IT share as `student` | Connection succeeds | Passed |
| Connect to Finance share as `finance-1` | Connection succeeds | Passed |
| Connect to HR share as `hr-1` | Connection succeeds | Passed |
| Connect to Operations share as `operation-1` | Connection succeeds | Passed |
| Connect to Shared share as `finance-1` | Connection succeeds | Passed |
| Unauthorized Finance-to-HR access | Access denied | Passed |
| Unauthorized HR-to-Finance access | Access denied | Passed |

## 6. Remote Administration Tests

| Test | Expected Result | Result |
|---|---|---|
| Check SSH service | Service active | Verified |
| Connect from Mac using SSH | Remote connection succeeds | Verified |
| Check UFW status | Firewall enabled with required rules | Verified |
| Inspect listening services | Identify active listening services | Verified |

## 7. Backup Verification

A compressed backup archive was created containing:

- `/srv/company`
- `/etc/samba/smb.conf`

The archive was transferred to the Mac host.

Its integrity was checked using:

```bash
tar -tzf ~/Downloads/apex-backup-2026-12-05.tar.gz >/dev/null && echo "Backup archive is valid"
```

**Expected result:** The archive passes the integrity check.

**Observed result:** Backup archive integrity verified successfully.

## 8. Overall Test Results

The main file-sharing and access-control requirements were tested successfully in the virtualized lab environment.

The tests demonstrated that:

- Departmental users could access their assigned resources.
- Unauthorized departmental access was restricted.
- Shared resources were accessible to authorized employees.
- Samba shares were accessible from macOS.
- Remote SSH administration worked.
- A backup archive could be created, transferred, and verified.

## 9. Testing Limitations

The project has not undergone a complete backup restoration test.

Additional testing would be required before considering the server ready for production use, including recovery testing, long-term monitoring, and security validation.
