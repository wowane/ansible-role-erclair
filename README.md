# 📸 ansible-role-erclair

Ansible role to install and configure [erclair](https://github.com/wowane/erclair-app) on **Debian 13**, each service runs natively, as a systemd unit. Everything can be on one server, which is the default, or [on several](#-several-servers).

| Unit | Service | Listens on |
|---|---|---|
| `erclair-sftpgo` | FTP server for the cameras (SFTPGo) | 2121 and 50000-50010, HTTP on 127.0.0.1:8080 |
| `erclair-api` | API, which also migrates the database when it starts | 127.0.0.1:5000 |
| `erclair-worker` | Photo import | nothing |
| `erclair-web` | Web app | 127.0.0.1:3000 |

## 📋 Before you start

The role does not install these:

- **PostgreSQL**, [prepared for erclair](#-prepare-postgresql);
- **S3 storage**, with a private bucket and a key that can list, read, write and delete in it;
- **a reverse proxy** with HTTPS, which forwards your domain to `127.0.0.1:3000` and sets `X-Forwarded-For`;
- **firewall rules**: open 443 (and 80) for browsers, 2121 and 50000-50010 for cameras.

The server needs Internet access: the role builds the release on it.

### 🐘 Prepare PostgreSQL

erclair needs one database and two roles: `erclair` owns the database, and `sftpgo` only sees its own schema.

**On the same server as erclair**, this playbook installs PostgreSQL and prepares it. Run it before the role, with the variables of the [inventory](#-usage).

```bash
ansible-galaxy collection install community.postgresql
```

```yaml
# postgresql.yml
- name: Prepare PostgreSQL for erclair
  hosts: erclair
  become: true
  tasks:
    - name: Install PostgreSQL
      ansible.builtin.apt:
        name: [acl, postgresql, python3-psycopg2]
        update_cache: true

    - name: Prepare the database
      become: true
      become_user: postgres
      block:
        - name: Create the roles
          community.postgresql.postgresql_user:
            name: "{{ item.name }}"
            password: "{{ item.password }}"
          loop:
            - { name: erclair, password: "{{ erclair_postgres_password }}" }
            - { name: sftpgo, password: "{{ erclair_sftpgo_postgres_password }}" }
          no_log: true

        - name: Create the database
          community.postgresql.postgresql_db:
            name: erclair
            owner: erclair

        - name: Create SFTPGo's schema
          community.postgresql.postgresql_schema:
            login_db: erclair
            name: sftpgo
            owner: sftpgo

        - name: Keep SFTPGo in its schema
          community.postgresql.postgresql_query:
            login_db: erclair
            query: "{{ item }}"
          loop:
            - ALTER ROLE sftpgo SET search_path = sftpgo
            - REVOKE ALL ON SCHEMA public FROM sftpgo
          changed_when: false
```

**On another server, or a managed one**, run this once with `psql`, as the administrator, and set `erclair_postgres_host`:

```sql
CREATE ROLE erclair LOGIN PASSWORD 'change-me';
CREATE DATABASE erclair OWNER erclair;
\connect erclair
CREATE ROLE sftpgo LOGIN PASSWORD 'change-me-too';
CREATE SCHEMA sftpgo AUTHORIZATION sftpgo;
ALTER ROLE sftpgo SET search_path = sftpgo;
GRANT CONNECT ON DATABASE erclair TO sftpgo;
REVOKE ALL ON SCHEMA public FROM sftpgo;
```

## 🚀 Usage

Install the role from this repository. Add `,vX.Y.Z` at the end of the address for a given [release](https://github.com/wowane/ansible-role-erclair/releases):

```bash
ansible-galaxy role install git+https://github.com/wowane/ansible-role-erclair.git
```

Variables go in the inventory, in the `group_vars` of the servers' group:

```text
inventory/
├── hosts.yml
└── group_vars/
    └── erclair/
        ├── vars.yml
        └── vault.yml    # encrypted with Ansible Vault
playbook.yml
```

```yaml
# inventory/hosts.yml
erclair:
  hosts:
    photos.example.com:
```

```yaml
# inventory/group_vars/erclair/vars.yml
erclair_version: "0.6.0"
erclair_public_url: https://photos.example.com
erclair_ftp_public_host: ftp.example.com

erclair_s3_endpoint: https://s3.fr-par.scw.cloud
erclair_s3_region: fr-par
erclair_s3_bucket: my-erclair-photos
```

```yaml
# inventory/group_vars/erclair/vault.yml
erclair_secret_key: change-me
erclair_admin_password: change-me
erclair_postgres_password: change-me
erclair_sftpgo_postgres_password: change-me
erclair_sftpgo_admin_password: change-me
erclair_sftpgo_service_password: change-me
erclair_s3_access_key_id: change-me
erclair_s3_secret_access_key: change-me
```

The playbook then only names the role:

```yaml
# playbook.yml
- name: Install erclair
  hosts: erclair
  become: true
  roles:
    - ansible-role-erclair
```

```bash
ansible-vault encrypt inventory/group_vars/erclair/vault.yml
ansible-playbook -i inventory/hosts.yml playbook.yml --ask-vault-pass
```

All the variables, with their defaults, are in [defaults/main.yaml](defaults/main.yaml).

Any other [variable of a service](https://github.com/wowane/erclair-app/tree/main/docs/services) goes through `erclair_sftpgo_extra_env`, `erclair_api_extra_env`, `erclair_worker_extra_env` or `erclair_web_extra_env`:

```yaml
erclair_api_extra_env:
  API_LOCALE: fr
erclair_web_extra_env:
  WEB_LOCALE: fr
```

Each service can be left out with `erclair_sftpgo_enabled`, `erclair_api_enabled`, `erclair_worker_enabled` or `erclair_web_enabled` set to `false`. To run the role for one service only, use the tags `sftpgo`, `api`, `worker` and `web`.

### 🌐 Several servers

Turn every service off for the group, then on where it runs.

```yaml
# inventory/group_vars/erclair/vars.yml, in addition to the variables above
erclair_sftpgo_enabled: false
erclair_api_enabled: false
erclair_worker_enabled: false
erclair_web_enabled: false

erclair_postgres_host: 10.0.0.10
erclair_sftpgo_url: http://10.0.0.11:8080
erclair_api_url: http://10.0.0.12:5000
erclair_api_trusted_proxies: 10.0.0.14  # the web servers, and the reverse proxy if it is not on them
```

```yaml
# inventory/hosts.yml
erclair:
  hosts:
    ftp.example.com:
      erclair_sftpgo_enabled: true
      erclair_sftpgo_http_listen_address: 10.0.0.11
    api.example.com:
      erclair_api_enabled: true
      erclair_api_listen_address: 10.0.0.12
    worker.example.com:
      erclair_worker_enabled: true
    web.example.com:
      erclair_web_enabled: true
      erclair_web_listen_address: 10.0.0.14
```

Run **exactly one** worker, one API and one SFTPGo. Only the web app can be on several servers.

These connections are not encrypted and carry passwords: keep them on a private network, and only open what is needed.

| To | Port | From |
|---|---|---|
| SFTPGo | 8080 | API, worker |
| API | 5000 | Web app |
| Web app | 3000 | Reverse proxy |
| PostgreSQL | 5432 | SFTPGo, API, worker |
| S3 | the provider's | API, worker, browsers |
| SFTPGo | 2121, 50000-50010 | Cameras |

- Run one playbook for all the servers, without `serial`.
- Turning a service off does not remove it. To move the worker, first run `systemctl disable --now erclair-worker` on its old server.

### 🔒 FTPS

Without a certificate, FTP passwords and photos travel unencrypted. Give SFTPGo one, readable by the user `sftpgo`:

```yaml
erclair_ftp_tls_certificate_file: /etc/ssl/erclair/ftp.crt
erclair_ftp_tls_certificate_key_file: /etc/ssl/erclair/ftp.key
erclair_ftp_tls_mode: 1  # refuse plain FTP; 0 lets each camera choose
```

After a renewal, run `systemctl reload erclair-sftpgo`.

## 🔄 Update

Back up the database, change `erclair_version`, and run the playbook again.

To go back, set the previous version and run the playbook again. If the database was migrated in between, restore the backup too.

## 🔍 On the server

```bash
systemctl status 'erclair-*'
journalctl -u erclair-api -f
curl -s http://127.0.0.1:3000/api/health   # also says whether SFTPGo and S3 answer
```

| Path | Content |
|---|---|
| `/etc/erclair/*.env` | Configuration and secrets, readable by root only |
| `/opt/erclair/releases/<version>` | erclair, built |
| `/opt/erclair/tools` | SFTPGo, uv, Python, Node |
| `/srv/sftpgo/erclair` | Photos received and not imported yet |
