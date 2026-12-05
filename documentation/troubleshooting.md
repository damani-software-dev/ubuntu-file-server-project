# Troubleshooting

## 1. Overview

This document records issues encountered while configuring and administering the Ubuntu file server, along with the steps taken to investigate and resolve them.

## 2. Samba Share Access Denied

**Problem**

Users received access-denied errors when attempting to connect to departmental Samba shares.

**Investigation**

The Samba configuration was reviewed alongside the Linux group names.

It was discovered that some group names in the Samba configuration did not match the actual Linux group names.

Linux group names are case-sensitive.

**Resolution**

The group names in `/etc/samba/smb.conf` were corrected to match the existing Linux groups.

The configuration was validated using:

```bash
testparm -s
```

Samba was restarted:

```bash
sudo systemctl restart smbd
```

**Result**

The authorized users were able to connect to their departmental shares.

## 3. Connecting to Samba from macOS

**Problem**

The macOS Finder client initially failed to connect to the Ubuntu Samba server.

**Investigation**

The connection address, share name, and authentication details were reviewed.

The server's IP address and the correct case-sensitive share name were used.

**Resolution**

The connection was made through Finder using:

**Go → Connect to Server**

Example:

```text
smb://finance-1@192.168.64.3/Finance
```

The user authenticated with their Samba credentials.

**Result**

The Finance share was successfully accessed from macOS.

## 4. Linux Permission and Group Ownership Issues

**Problem**

Access and file ownership behavior required troubleshooting while configuring departmental directories.

**Investigation**

Directory ownership, group membership, and permission modes were inspected using commands such as:

```bash
ls -ld /srv/company/Finance
id finance-1
```

**Resolution**

Directory ownership and permissions were reviewed and corrected where necessary.

The setgid bit was used on departmental directories to ensure newly created files inherit the department's group.

**Result**

Departmental users could create files in their assigned directories, and the expected group ownership was verified.

## 5. System Time Synchronization

**Problem**

The Ubuntu Server clock was significantly behind the expected time, despite the Chrony service being active.

**Investigation**

The following commands were used:

```bash
timedatectl
systemctl status chrony
chronyc tracking
```

The Chrony tracking information showed that the system clock was substantially behind the available time source.

**Resolution**

The clock was corrected using:

```bash
sudo chronyc makestep
```

The server date and time were checked again.

**Result**

The system clock was corrected, and package list updates subsequently completed successfully.

## 6. Troubleshooting Commands

| Command | Purpose |
|---|---|
| `systemctl status smbd` | Check Samba service status |
| `testparm -s` | Validate Samba configuration |
| `journalctl -u smbd` | Review Samba service logs |
| `ls -ld /path` | Inspect directory permissions and ownership |
| `id username` | Inspect user group membership |
| `getfacl /path` | Inspect access control lists |
| `chronyc tracking` | Inspect time synchronization |
| `sudo ufw status verbose` | Inspect firewall configuration |

## 7. Troubleshooting Approach

The following general approach was used during the lab:

1. Identify and describe the problem.
2. Gather information using relevant system commands.
3. Inspect the affected service, configuration, permissions, or logs.
4. Identify the underlying cause.
5. Apply a corrective change.
6. Retest to verify the result.

## 8. Lessons Learned

The troubleshooting exercises demonstrated the importance of:

- Checking Linux group names and capitalization.
- Understanding the relationship between Samba permissions and Linux filesystem permissions.
- Verifying service status before assuming a service is functioning correctly.
- Inspecting system time synchronization.
- Testing changes after modifying server configurations.
