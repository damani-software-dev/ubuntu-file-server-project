# Ubuntu File Server Project

A hands-on system administration project focused on deploying and configuring a centralized file server using Ubuntu Server and Samba.

## Project Overview

This project demonstrates the setup and administration of a Linux-based file server designed to provide centralized file storage and controlled access for a small organization.

The server uses Samba to allow users to access shared directories over a network. Linux users, groups, directory permissions, and access controls are used to separate departmental files and manage shared resources.

The project was built and tested in a virtualized lab environment.

## Objectives

- Configure an Ubuntu Server environment.
- Create and manage Linux user accounts and groups.
- Implement department-based file access permissions.
- Configure Samba for network file sharing.
- Restrict access to confidential departmental directories.
- Configure shared storage for all employees.
- Apply basic server security and maintenance practices.
- Create and verify a server backup.

## Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Server | Server operating system |
| Samba | Network file sharing |
| Linux permissions | File and directory access control |
| Linux users and groups | Account and department management |
| UFW | Firewall management |
| OpenSSH | Remote server administration |
| Chrony | Time synchronization |
| UTM | Virtual machine environment |

## Lab Environment

- **Server OS:** Ubuntu Server 26.04.1 LTS
- **Virtualization:** UTM
- **Architecture:** ARM64
- **CPU:** 2 virtual CPUs
- **Memory:** 2 GB
- **Virtual disk:** 30 GB
- **Client machine:** macOS on Apple Silicon

## Directory Structure

The server uses the following directory structure:

```text
/srv/company/
├── IT/
├── finance/
├── hr/
├── operations/
└── shared/
```

Each department has a dedicated directory. The Shared directory provides a common location accessible to all employees.

## Access Control

Access is managed through Linux groups and directory permissions.

| Department | Group | Directory access |
|---|---|---|
| IT | IT | IT directory |
| Finance | Finance | Finance directory |
| HR | HR | HR directory |
| Operations | Operation | Operations directory |
| All employees | Shared | Shared directory |

Departmental users can create and modify files within their own department's directory but cannot access other departments' private directories.

The Shared directory is accessible to all employees. A sticky bit is configured to restrict users from deleting or renaming files owned by other users.

## Implementation

The project includes:

1. Ubuntu Server installation and initial configuration.
2. Linux user and group creation.
3. Departmental directory creation.
4. Ownership and permission configuration.
5. Samba installation and share configuration.
6. Samba account management.
7. UFW firewall configuration.
8. SSH remote administration.
9. System time synchronization.
10. Automatic update configuration.
11. Backup creation and integrity verification.

## Testing and Verification

Testing was performed to verify that the configured access rules worked as intended.

Tests included:

- Departmental users accessing their assigned directories.
- Users creating files within their departments.
- Verification of inherited directory group ownership.
- Attempts to access unauthorized departmental directories.
- Access to the Shared directory.
- Samba share access from a macOS client.
- SSH connectivity to the Ubuntu Server.
- Backup archive integrity verification.

## Backup

A compressed archive was created containing the company directory structure and Samba configuration file.

The archive was transferred from the Ubuntu Server to the host Mac and its integrity was verified.

## Project Scope and Limitations

This is a virtualized learning project, not a production deployment.

The lab demonstrates practical system administration concepts, including Linux account management, permissions, network file sharing, service configuration, and basic server maintenance.

Additional production considerations would include scheduled off-site backups, tested recovery procedures, monitoring, and more restrictive network access policies.

## What I Learned

- Managing Linux users, groups, and permissions.
- Configuring and troubleshooting Samba shares.
- Applying directory-based access controls.
- Administering Linux services.
- Managing network access and firewall rules.
- Performing basic server maintenance and backups.

---

**Project status:** Lab implementation completed; documentation and further validation in progress.
