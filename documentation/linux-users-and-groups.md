# Linux User and Group Management

## 1. Overview

Linux user accounts and groups were configured to manage access to the Ubuntu file server.

Each employee has an individual Linux account. Department-based groups were created to simplify permission management and control access to departmental directories.

## 2. User Accounts

The following accounts were created for the lab environment:

| Username | Department | Job Title |
|---|---|---|
| `dam-lab` | IT | Senior System Administrator |
| `student` | IT | IT Support Technician |
| `finance-1` | Finance | Finance Manager |
| `finance-2` | Finance | Accountant |
| `finance-3` | Finance | Finance Assistant |
| `hr-1` | HR | HR Manager |
| `hr-2` | HR | HR Assistant |
| `operation-1` | Operations | Operations Officer |

## 3. Department Groups

The following Linux groups were created:

| Group | Purpose |
|---|---|
| `IT` | Manages access to IT departmental resources |
| `Finance` | Manages access to Finance departmental resources |
| `HR` | Manages access to HR departmental resources |
| `Operation` | Manages access to Operations departmental resources |
| `Shared` | Provides access to shared company resources |

## 4. User-to-Group Relationships

| User | Department Group | Shared Group |
|---|---|---|
| `dam-lab` | IT | Shared |
| `student` | IT | Shared |
| `finance-1` | Finance | Shared |
| `finance-2` | Finance | Shared |
| `finance-3` | Finance | Shared |
| `hr-1` | HR | Shared |
| `hr-2` | HR | Shared |
| `operation-1` | Operation | Shared |

## 5. Administrative Privileges

The `dam-lab` account is used for server administration.

The `student` account represents an IT Support Technician and does not have unrestricted sudo privileges.

Department membership does not automatically grant administrative privileges on the server.

## 6. Why Groups Were Used

Groups make access management easier because permissions can be assigned to a department rather than configured separately for every employee.

For example, when a new Finance employee joins, their account can be added to the `Finance` and `Shared` groups. This allows them to inherit the appropriate access without changing the permissions of existing employees.

## 7. Verification

User and group information can be inspected using the following commands:

| Command | Purpose |
|---|---|
| `id username` | Displays a user's UID, primary group and supplementary groups |
| `groups username` | Displays the groups a user belongs to |
| `getent passwd username` | Retrieves account information |
| `getent group groupname` | Retrieves group membership information |

Example:

```bash
id finance-1
```

This was used to verify the Finance user's group membership.
