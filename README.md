# WordPress LEMP Stack Ansible Playbook

Provision a production-ready LEMP stack (Linux, Nginx, MariaDB, PHP) and WordPress on **Debian 12 (Bookworm)** or later.

## Structure

```
Wordpress_playbook/
├── ansible.cfg              # Ansible configuration
├── requirements.yml         # Required collections
├── site.yml                 # Playbook entry point
├── inventory/
│   └── hosts.ini            # Target hosts
├── group_vars/
│   ├── all.yml              # Configurable variables
│   └── vault.yml            # Encrypted secrets placeholder
└── roles/
    ├── common/              # System prep, user & sudo, SSH hardening, firewall, timezone
    ├── nginx/               # Nginx install + vhost config
    ├── mariadb/             # MariaDB install + secure setup
    ├── php/                 # PHP-FPM install + config
    ├── wordpress/           # WordPress download + deploy
    └── ssl/                 # Let's Encrypt certificate (optional)
```

## Prerequisites

- **Control node** with Ansible >= 2.14 and `community.mysql` collection
- **Target server** running Debian 12 (Bookworm) with:
  - Python 3 installed
  - Root or existing sudo user with SSH key access for the first run
  - The playbook creates the `deploy` user, configures passwordless sudo, and hardens SSH access

## Quick Start

```bash
# 1. Install required collections
ansible-galaxy collection install -r requirements.yml

# 2. Edit inventory
vim inventory/hosts.ini

# 3. Configure variables
vim group_vars/all.yml

# 4. Encrypt secrets
ansible-vault encrypt group_vars/vault.yml
ansible-vault edit group_vars/vault.yml

# 5. Run the playbook
#    First run: connect as root to bootstrap the deploy user
ansible-playbook site.yml -u root --ask-vault-pass

#    Subsequent runs: connect as deploy (passwordless sudo configured)
ansible-playbook site.yml --ask-vault-pass
```

## Variables

### `group_vars/all.yml`

| Variable | Default | Description |
|---|---|---|
| `wp_site_name` | `example` | Site directory name under `/var/www/` |
| `wp_domain` | `example.com` | Server name / domain for nginx |
| `wp_db_name` | `wordpress` | WordPress database name (from vault) |
| `wp_db_user` | `wordpress` | WordPress database user (from vault) |
| `wp_db_host` | `localhost` | Database host |
| `wp_db_table_prefix` | `wp_` | WordPress table prefix |
| `php_version` | `8.2` | PHP version to install |
| `php_upload_max_filesize` | `64M` | PHP max upload size |
| `php_post_max_size` | `64M` | PHP max post size |
| `php_max_execution_time` | `300` | PHP max execution time (seconds) |
| `php_memory_limit` | `256M` | PHP memory limit |
| `php_fpm_pm` | `dynamic` | PHP-FPM process manager |
| `php_fpm_pm_max_children` | `50` | Max PHP-FPM child processes |
| `php_fpm_pm_start_servers` | `5` | PHP-FPM starting processes |
| `php_fpm_pm_min_spare_servers` | `5` | PHP-FPM min spare processes |
| `php_fpm_pm_max_spare_servers` | `35` | PHP-FPM max spare processes |
| `nginx_worker_processes` | `auto` | Nginx worker processes |
| `nginx_remove_default_site` | `true` | Remove default nginx site |
| `system_timezone` | `UTC` | System timezone |
| `ssl_enabled` | `true` | Enable Let's Encrypt SSL |
| `ssl_admin_email` | `admin@{{ wp_domain }}` | Email for Let's Encrypt |

### `group_vars/vault.yml` (encrypted)

| Variable | Description |
|---|---|
| `vault_db_root_password` | MariaDB root password |
| `vault_db_name` | WordPress database name |
| `vault_db_user` | WordPress database user |
| `vault_db_password` | WordPress database password |

## Roles

### common
- Updates apt cache and upgrades all packages
- Installs essential packages (curl, wget, unzip, git, ufw, acl, sudo, openssh-server)
- Creates `deploy` user (from inventory) and adds to `sudo` group
- Grants passwordless sudo via `/etc/sudoers.d/deploy` drop-in
- Hardens SSH:
  - Disables password authentication
  - Enables public key authentication
  - Disables challenge-response authentication
  - Disables root login
  - Ensures `~/.ssh` (0700) and `~/.ssh/authorized_keys` (0600) with correct ownership
- Configures UFW firewall (SSH 22, HTTP 80, HTTPS 443)
- Sets system timezone

### nginx
- Installs Nginx from Debian repos
- Deploys WordPress server block with:
  - Pretty permalink rewrite rules
  - PHP-FPM via Unix socket
  - Gzip compression
  - Static asset caching
  - Conditional SSL support (auto-detects Let's Encrypt certs)
- Removes default Nginx site
- Enables and starts Nginx

### mariadb
- Installs MariaDB server and Python MySQL driver
- Sets root password (idempotent check)
- Removes anonymous users and test database
- Disallows remote root login
- Creates WordPress database and user with least-privilege grants

### php
- Installs PHP 8.2+ and required extensions (fpm, mysql, curl, gd, mbstring, xml, xmlrpc, soap, intl, zip)
- Configures php.ini (upload_max_filesize, post_max_size, max_execution_time, memory_limit)
- Deploys PHP-FPM pool configuration
- Enables and starts php-fpm

### wordpress
- Downloads latest WordPress from wordpress.org
- Extracts to `/var/www/{{ wp_site_name }}`
- Sets correct ownership (www-data) and permissions (755 dirs / 644 files)
- Fetches salts from WordPress secret-key API (falls back to local generation)
- Deploys `wp-config.php` with DB credentials and salts
- Creates `uploads` directory with correct permissions

### ssl
- Installs Certbot and Nginx plugin
- Obtains Let's Encrypt certificate (standalone challenge, temporarily stops Nginx)
- Sets up automatic daily renewal via cron
- Only runs when `ssl_enabled: true`

## Idempotency

The playbook is safe to run multiple times:
- WordPress downloads and config are skipped if `wp-config.php` already exists
- MariaDB root password is only set on first run
- SSL certificate is only requested if not already present
- All `community.mysql` tasks are idempotent by design
- Handlers only trigger on config changes

## Example Inventory

```ini
[webservers]
192.168.1.100 ansible_user=deploy

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

## Security Notes

- Encrypt `group_vars/vault.yml` with `ansible-vault encrypt`
- Use `--ask-vault-pass` (never hardcode passwords)
- MariaDB root password is set via `mysql_native_password`
- UFW restricts to SSH, HTTP, and HTTPS only
- SSH is hardened: password auth disabled, root login disabled, key-based auth enforced
- Nginx denies access to hidden files
- PHP-FPM listens on Unix socket (local only)
