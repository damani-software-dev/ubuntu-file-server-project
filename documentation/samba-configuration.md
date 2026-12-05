# Samba Configuration

## 1. Overview

Samba was installed and configured on the Ubuntu Server to provide network file sharing.

It allows client computers, including macOS, to connect to shared directories using the SMB protocol.

Each department has a dedicated Samba share, while the Shared directory is accessible to all employees.

## 2. Samba Installation

Samba was installed using the Ubuntu package manager.

```bash
sudo apt update
sudo apt install samba -y
```

The Samba service was checked using:

```bash
sudo systemctl status smbd
```

The service was confirmed to be active and running.

## 3. Share Configuration

The Samba configuration file is located at:

```text
/etc/samba/smb.conf
```

A backup of the original configuration was created before making changes.

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.backup
```

The following shares were configured:

| Share | Directory | Authorized group |
|---|---|---|
| IT | `/srv/company/IT` | IT |
| Finance | `/srv/company/Finance` | Finance |
| HR | `/srv/company/HR` | HR |
| Operations | `/srv/company/Operations` | Operation |
| Shared | `/srv/company/Shared` | Shared |

## 4. Share Access Settings

The departmental shares use the following configuration pattern:

```ini
[Finance]
    path = /srv/company/Finance
    browseable = yes
    read only = no
    valid users = @Finance
    force group = Finance
    create mask = 0660
    directory mask = 2770
```

The configuration provides the following behavior:

- `path`: Specifies the directory being shared.
- `browseable`: Allows the share to appear in network browsing.
- `read only = no`: Allows authorized users to write to the share, subject to filesystem permissions.
- `valid users`: Restricts access to members of the specified group.
- `force group`: Assigns the specified group to files created through the share.
- `create mask`: Sets the maximum permissions for newly created files.
- `directory mask`: Sets the maximum permissions for newly created directories.

The same configuration pattern was applied to the other departmental shares using their corresponding paths and groups.

## 5. Samba Authentication

Samba accounts were created for the employee accounts.

Example:

```bash
sudo smbpasswd -a finance-1
```

Samba maintains its own authentication database. Samba passwords are managed separately from Linux account passwords.

No passwords are included in this repository.

## 6. Configuration Validation

Before restarting Samba, the configuration was checked using:

```bash
testparm -s
```

This checks the Samba configuration for errors and displays the effective settings.

After validation, the service was restarted:

```bash
sudo systemctl restart smbd
```

## 7. Firewall Configuration

The Ubuntu firewall was configured to allow Samba and SSH traffic.

```bash
sudo ufw allow samba
sudo ufw allow OpenSSH
```

Firewall status was checked using:

```bash
sudo ufw status verbose
```

## 8. Connecting from macOS

The file server was accessed from macOS using Finder.

The connection process was:

1. Open Finder.
2. Select **Go → Connect to Server**.
3. Enter the SMB server address.
4. Authenticate using an authorized Samba account.
5. Access the corresponding departmental share.

Example connection address:

```text
smb://finance-1@192.168.64.3/Finance
```

The server's IP address in this example is the lab address used during testing.

## 9. Testing and Verification

The Samba shares were tested from the Mac client.

Testing included:

- Connecting to departmental shares using authorized accounts.
- Creating files and folders in authorized shares.
- Verifying that unauthorized departmental access was denied.
- Accessing the Shared directory.
- Confirming that Samba authentication worked.

## 10. Troubleshooting

During configuration, access-denied errors occurred because group names in the Samba configuration did not match the actual Linux group names.

Linux group names are case-sensitive.

The group names were corrected, the configuration was validated using `testparm`, and Samba was restarted.

This resolved the access issue.

## 11. Security Considerations

- Samba authentication is required for access.
- Departmental shares restrict users through group membership.
- Linux filesystem permissions provide an additional layer of access control.
- Samba passwords should never be committed to source control.
- Network access should be restricted to trusted networks in a production deployment.
