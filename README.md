# ansible-roles-linux

Reusable Ansible roles for Linux server baseline configuration. Targets Debian/Ubuntu.

## Roles

### linux_base

Base system configuration including hostname, timezone, locale, essential packages, SSH hardening, UFW firewall, and NTP.

| Variable | Default | Description |
|---|---|---|
| `linux_base_hostname` | `inventory_hostname` | System hostname |
| `linux_base_timezone` | `Europe/Zurich` | System timezone |
| `linux_base_locale` | `de_CH.UTF-8` | System locale |
| `linux_base_ssh_password_auth` | `true` | Allow SSH password authentication |
| `linux_base_ssh_max_auth_tries` | `3` | SSH MaxAuthTries |
| `linux_base_essential_packages` | *(see defaults)* | List of packages to install |

### linux_updates

Apt updates, upgrades, and unattended-upgrades configuration.

| Variable | Default | Description |
|---|---|---|
| `linux_updates_upgrade_type` | `safe` | Upgrade type: safe, full, dist |
| `linux_updates_auto_reboot` | `false` | Automatic reboot after updates |
| `linux_updates_auto_reboot_time` | `02:00` | Reboot time if auto-reboot enabled |

### linux_nginx

Nginx installation and configuration with vhost management.

| Variable | Default | Description |
|---|---|---|
| `linux_nginx_worker_processes` | `auto` | Nginx worker processes |
| `linux_nginx_worker_connections` | `1024` | Nginx worker connections |
| `linux_nginx_client_max_body_size` | `64m` | Max request body size |
| `linux_nginx_vhosts` | `[]` | List of vhost configurations |

### linux_monitoring

Azure Monitor Agent installation and workspace registration.

| Variable | Default | Description |
|---|---|---|
| `linux_monitoring_ama_version` | `latest` | AMA package version |
| `linux_monitoring_workspace_id` | *(required)* | Log Analytics workspace ID |
| `linux_monitoring_workspace_key` | *(required)* | Log Analytics workspace key |

### linux_backup_agent

Veeam Agent for Linux installation and backup job configuration.

| Variable | Default | Description |
|---|---|---|
| `linux_backup_veeam_repo_url` | *(required)* | Veeam APT repository URL |
| `linux_backup_target` | `/mnt/backup` | Backup target path |
| `linux_backup_schedule` | `0 2 * * *` | Backup cron schedule |
| `linux_backup_retention_points` | `7` | Number of restore points to keep |

## Usage

Install requirements:

```bash
ansible-galaxy collection install -r requirements.yml
```

Example playbook:

```yaml
---
- hosts: all
  become: true
  roles:
    - linux_base
    - linux_updates
    - linux_nginx
    - linux_monitoring
    - linux_backup_agent
```
