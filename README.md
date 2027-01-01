# ansible-role-erclair

Ansible role to install and configure [erclair](https://github.com/wowane/erclair-app) on **Debian 13**, each service runs natively, as a systemd unit.

| Unit | Service | Listens on |
|---|---|---|
| `erclair-sftpgo` | FTP server for the cameras (SFTPGo) | 2121 and 50000-50010, HTTP on 127.0.0.1:8080 |
| `erclair-api` | API, which also migrates the database when it starts | 127.0.0.1:5000 |
| `erclair-worker` | Photo import | nothing |
| `erclair-web` | Web app | 127.0.0.1:3000 |

## Before you start

The role does not install these:

- **PostgreSQL**, with the two roles below;
- **S3 storage**, with a private bucket and a key that can list, read, write and delete in it;
- **a reverse proxy** with HTTPS, which forwards your domain to `127.0.0.1:3000` and sets `X-Forwarded-For`;
- **firewall rules**: open 443 (and 80) for browsers, 2121 and 50000-50010 for cameras.

The server needs Internet access: the role builds the release on it. Python and Node come with the role, in `/opt/erclair`; those of Debian are left alone.

Prepare PostgreSQL once, as its administrator, with `psql`:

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

## Usage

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
- hosts: erclair
  become: true
  roles:
    - ansible-role-erclair
```

```bash
ansible-vault encrypt inventory/group_vars/erclair/vault.yml
ansible-playbook -i inventory/hosts.yml playbook.yml --ask-vault-pass
```

These variables are required, except `erclair_version`, `erclair_s3_region` and `erclair_s3_bucket`. All the variables, with their defaults, are in [defaults/main.yaml](defaults/main.yaml). To give one server another value, such as a version to try first, use `inventory/host_vars/<server>.yml`.

Any other [variable of a service](https://github.com/wowane/erclair-app/tree/main/docs/services) goes through `erclair_sftpgo_extra_env`, `erclair_api_extra_env`, `erclair_worker_extra_env` or `erclair_web_extra_env`:

```yaml
erclair_api_extra_env:
  API_LOCALE: fr
erclair_web_extra_env:
  WEB_LOCALE: fr
```

The tags `sftpgo` and `erclair` run one half of the role.

### FTPS

Without a certificate, FTP passwords and photos travel unencrypted. Give SFTPGo one, readable by the user `sftpgo`:

```yaml
erclair_ftp_tls_certificate_file: /etc/ssl/erclair/ftp.crt
erclair_ftp_tls_certificate_key_file: /etc/ssl/erclair/ftp.key
erclair_ftp_tls_mode: 1  # refuse plain FTP; 0 lets each camera choose
```

After a renewal, run `systemctl reload erclair-sftpgo`.

## Update

Back up the database, change `erclair_version` in `group_vars`, and run the playbook again. The new release is built while the old one runs, then the services restart.

One service can run another release:

```yaml
erclair_version: "0.6.0"
erclair_worker_version: "0.5.1"
```

- `erclair_sftpgo_version` is separate, as SFTPGo has its own releases.
- When a release changes the major version in its `.nvmrc`, change `erclair_node_version` too. Python follows the release by itself.
- Going back to an older release does not undo the database migrations: if there were any in between, restore the backup too.
- Releases and tools no longer used are removed from `/opt/erclair`.

## On the server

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
