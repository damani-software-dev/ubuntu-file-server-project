# Linux File and Directory Permissions

## 1. Overview

Linux file and directory permissions were configured to control access to departmental resources on the Ubuntu file server.

Ownership, group membership, permission modes, and special permission bits were used to enforce the required access restrictions.

## 2. Ownership

Linux assigns an owner and a group to each file and directory.

For this project:

- **Owner:** `dam-lab`
- **Group:** The department's corresponding Linux group.

This allows the server administrator to manage the directory while department members receive access through group membership.

Ownership can be inspected using:

```bash
ls -ld /srv/company/Finance
```

## 3. Basic Permissions

Linux uses three basic permission types:

| Permission | Files | Directories |
|---|---|---|
| Read (`r`) | View file contents | List directory contents |
| Write (`w`) | Modify file contents | Create, delete or rename entries |
| Execute (`x`) | Run a file as a program | Enter or traverse a directory |

Permissions apply to three categories:

- Owner
- Group
- Others

## 4. Permission Modes Used

### 750 — Administrative and restricted access

| Category | Permission |
|---|---|
| Owner | Read, write, execute |
| Group | Read, execute |
| Others | No access |

### 2770 — Departmental directories

The `2` enables the setgid bit.

| Category | Permission |
|---|---|
| Owner | Read, write, execute |
| Group | Read, write, execute |
| Others | No access |

The setgid bit causes newly created files and subdirectories to inherit the directory's group.

This helps maintain consistent departmental group ownership.

### 3770 — Shared directory

The `3` enables both setgid and the sticky bit.

| Category | Permission |
|---|---|
| Owner | Read, write, execute |
| Group | Read, write, execute |
| Others | No access |

The sticky bit restricts users from deleting or renaming entries owned by other users within the shared directory, subject to directory ownership and privileges.

## 5. Directory Structure and Permissions

The following directories were configured:

| Directory | Group | Permission |
|---|---|---|
| `/srv/company/IT` | IT | 2770 |
| `/srv/company/finance` | Finance | 2770 |
| `/srv/company/hr` | HR | 2770 |
| `/srv/company/operations` | Operation | 2770 |
| `/srv/company/shared` | Shared | 3770 |

All departmental directories use the setgid bit to maintain group inheritance.

The Shared directory uses both setgid and the sticky bit.

## 6. Commands Used

| Command | Purpose |
|---|---|
| `ls -ld /path` | Inspect directory ownership and permissions |
| `chmod 2770 /path` | Set departmental directory permissions |
| `chmod 3770 /path` | Set shared directory permissions |
| `chown user:group /path` | Change ownership and group ownership |
| `id username` | Verify group membership |
| `getfacl /path` | Inspect access control lists |

## 7. Access Verification

Permission testing was performed using different employee accounts.

Tests included:

- Finance users accessing the Finance directory.
- HR users accessing the HR directory.
- Operations users accessing the Operations directory.
- Users being denied access to unauthorized departmental directories.
- Employees accessing the Shared directory.
- Verification of inherited group ownership on newly created files.

## 8. Key Takeaways

This project demonstrates how Linux permissions and group-based access control can be used to separate departmental resources.

The setgid bit simplifies group ownership management, while the sticky bit provides additional protection in shared writable directories.
