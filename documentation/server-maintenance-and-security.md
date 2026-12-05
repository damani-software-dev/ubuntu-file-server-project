# Server Maintenance and Security

## 1. Overview

Basic server security and maintenance practices were implemented to maintain the Ubuntu Server environment and support reliable operation of the file server.

This included remote administration, firewall configuration, time synchronization, package updates, and inspection of network services.

## 2. Remote Administration (SSH)

OpenSSH was used to allow remote administration of the Ubuntu Server from the macOS host.

The SSH service was checked using:

```bash
sudo systemctl status ssh
```

The server's IP address was used to establish a remote connection.

Example:

```bash
ssh dam-lab@192.168.64.3
```

SSH allows administrators to manage the server without directly using the virtual machine console.

## 3. Firewall Management (UFW)

UFW was used to manage incoming network access.

The following rules were configured:

```bash
sudo ufw allow OpenSSH
sudo ufw allow samba
```

Firewall status was verified using:

```bash
sudo ufw status verbose
```

SSH and Samba traffic were allowed to support remote administration and network file sharing.

For a production environment, these rules should be reviewed and restricted to trusted network addresses where appropriate.

## 4. Time Synchronization

Chrony was used for system time synchronization.

The service was checked using:

```bash
systemctl status chrony
```

Time synchronization information was inspected using:

```bash
chronyc tracking
```

During maintenance, the server clock was found to be significantly behind the expected time.

The clock was corrected using:

```bash
sudo chronyc makestep
```

Accurate system time is important for reliable logs, authentication, and scheduled maintenance.

## 5. Package Management and Updates

APT was used to maintain the installed software packages.

The package list was refreshed using:

```bash
sudo apt update
```

Available upgrades were checked using:

```bash
apt list --upgradable
```

A simulated upgrade was performed to review pending package changes without installing them:

```bash
sudo apt-get upgrade -s
```

The simulation reported no packages requiring upgrades at the time of the check.

## 6. Automatic Updates

The `unattended-upgrades` service was checked using:

```bash
systemctl status unattended-upgrades
```

The service was found to be active.

The automatic update configuration was inspected using:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Both package-list updates and unattended upgrades were enabled in the configuration.

## 7. Network Service Inspection

Listening network services were inspected using:

```bash
sudo ss -tulpn
```

This command displays listening TCP and UDP sockets, local addresses, ports, and associated processes where available.

The inspection identified services associated with SSH, Samba, DNS resolution, and time synchronization.

This helps administrators understand which services are listening for network connections.

## 8. Maintenance Commands

| Command | Purpose |
|---|---|
| `systemctl status ssh` | Check SSH service status |
| `systemctl status smbd` | Check Samba service status |
| `sudo ufw status verbose` | Inspect firewall rules |
| `sudo apt update` | Refresh package information |
| `apt list --upgradable` | Check available upgrades |
| `chronyc tracking` | Inspect time synchronization |
| `sudo ss -tulpn` | Inspect listening network services |

## 9. Security Considerations

The lab demonstrates basic server security practices.

Additional measures that should be considered before production deployment include:

- Restricting SSH access to trusted administrators and networks.
- Limiting Samba access to authorized network ranges.
- Reviewing authentication and password policies.
- Monitoring system logs and failed login attempts.
- Scheduling and monitoring backups.
- Testing restoration procedures.
- Reviewing automatic update policies and results.

## 10. Project Limitations

The server was configured in a virtualized learning environment.

Although basic security and maintenance checks were performed, this project does not represent a complete production security implementation.

Further hardening, monitoring, backup automation, and recovery testing would be required for a production environment.
