# ansible-ezproxy

[![License: EUPL-1.2](https://img.shields.io/badge/License-EUPL--1.2-blue.svg)](LICENSE)

Ansible role to install, update and configure **EZproxy (self-hosted)** on Linux.

[EZproxy](https://help.oclc.org/Library_Management/EZproxy) is an OCLC proxy server that enables libraries to provide remote access to licensed electronic resources.

> **[Version française / French version](README.fr.md)**

## Features

- Automatic installation and update of the EZproxy binary (with SHA256 verification)
- WSKey (Web Services Key) configuration
- systemd service creation
- Deployment of configuration files (`config.txt`, `user.txt`)
- External stanza management (user-provided database configuration files)
- Local and/or CAS authentication or Shibboleth (SAML 2.0)

## Requirements

- Ansible >= 2.10
- Target server running Linux with systemd. The role targets EL 7–10, Ubuntu 20.04/22.04/24.04, and Debian 11/12.
- For RHEL 10 and AlmaLinux 10, use a maintained ansible-core release supporting Python 3.12 on managed nodes (for example 2.21) and the target's system Python. The target needs access to its package repositories for `acl` and `python3-libselinux` and to the configured EZproxy download URLs. Use an OCLC EZproxy binary supported on your target OS and architecture.
- Root access (`become: true`)
- A valid OCLC WSKey ([get a WSKey](https://help.oclc.org/Library_Management/EZproxy/Install_and_update_EZproxy))

## Installation

The role supports fresh installations and subsequent updates through the native systemd unit at `/etc/systemd/system/ezproxy.service`. On failure, systemd waits three seconds before restarting EZproxy. Migration from SysV is unsupported.

```bash
ansible-galaxy install gmanaud.ezproxy
```

Or add to your `requirements.yml`:

```yaml
roles:
  - name: gmanaud.ezproxy
```

Then run:

```bash
ansible-galaxy install -r requirements.yml
```

## Role structure

```
ansible-ezproxy/
├── defaults/main.yml         # Default variables
├── handlers/main.yml         # Handler (restart EZproxy)
├── meta/main.yml             # Galaxy metadata
├── tasks/
│   ├── main.yml              # Task orchestration
│   ├── preflight.yml         # Pre-flight checks
│   ├── setup_prepare.yml     # Preparation (user, directories, SHA256)
│   ├── setup_binary.yml      # Binary install/update
│   ├── setup_wskey.yml       # WSKey configuration
│   ├── setup_service.yml     # systemd service creation
│   ├── configure_ssl.yml     # Optional HTTPS certificate deployment
│   └── configure.yml         # Config and stanza deployment
├── templates/
│   ├── ezproxy.service.j2    # Native systemd unit
│   ├── config.txt.j2         # config.txt template
│   └── user.txt.j2           # user.txt template
├── examples/
│   ├── playbook.yml          # Example playbook
│   └── inventory/            # Example inventory
├── tests/
│   ├── inventory             # Test inventory
│   └── test.yml              # Test playbook
├── LICENSE                   # EUPL-1.2
└── README.md
```

## Role Variables

All variables are defined in `defaults/main.yml` with their defaults. Override them in your `group_vars` or `host_vars`.

A complete example inventory is available in `examples/inventory/`.

### Network / identity

| Variable | Description | Default |
|----------|-------------|---------|
| `ezproxy_url` | Public URL (`Name` directive) | `ezproxy.example.com` |
| `ezproxy_ip` | Listening IP (`Interface` directive) | `127.0.0.1` |
| `ezproxy_port_http` | HTTP port (`LoginPort`) | `80` |
| `ezproxy_port_https` | HTTPS port (`LoginPortSSL`) | `443` |

### HTTPS certificate

By default the role leaves EZproxy’s `ssl/` directory alone. To manage HTTPS, choose one of the following inventory configurations. Both require a PEM server certificate and a matching private key without a PEM passphrase.

#### Use files already on the EZproxy server

Set all three absolute paths on each managed host. The role checks the files on that host and copies them into EZproxy’s certificate directory. The private key stays on the server. Ansible must be able to read the files, including any symlink targets.

```yaml
ezproxy_ssl_remote_src: true
ezproxy_ssl_cert_src: /etc/letsencrypt/live/proxy.uni.edu/cert.pem
ezproxy_ssl_key_src: /etc/letsencrypt/live/proxy.uni.edu/privkey.pem
ezproxy_ssl_chain_src: /etc/letsencrypt/live/proxy.uni.edu/chain.pem
ezproxy_ssl_certificate_number: 2
```

#### Upload files from the Ansible controller

With `ezproxy_ssl_remote_src: false` (the default), paths refer to the controller. Protect the private key with Ansible Vault (`ansible-vault encrypt ssl/privkey.pem`). The intermediate CA chain is optional for uploads. Omitting it removes any previous `.ca` for the selected number.

```yaml
ezproxy_ssl_remote_src: false
ezproxy_ssl_cert_src: "{{ playbook_dir }}/ssl/cert.pem"
ezproxy_ssl_key_src: "{{ playbook_dir }}/ssl/privkey.pem"
ezproxy_ssl_chain_src: "{{ playbook_dir }}/ssl/chain.pem"
ezproxy_ssl_certificate_number: 2
```

#### Activation and renewal

Choose an unused certificate number for the first deployment (default `1`). The role replaces the selected number’s files under `{{ ezproxy_install_dir }}/ssl/` (`00000002.crt`, `.key` and `.ca` in these examples), sets their mode to `0600` and writes the number to `ssl/active`. For proxy by hostname, cover both the public name and its wildcard, for example `proxy.uni.edu` and `*.proxy.uni.edu`.

Rerun the role after renewal, including automated renewals on the server. EZproxy uses copies of the files. Changes trigger a restart. To stop managing certificates without deleting or deactivating them, set `ezproxy_ssl_remote_src: false` and clear all three paths.

### F5 BIG-IP load balancing

This TLS bridging example uses `proxy.uni.edu` as the public proxy name and `proxy1.uni.edu` and `proxy2.uni.edu` as backend pool members. BIG-IP terminates browser TLS and opens a separate TLS connection to the selected EZproxy server. Replace the documentation IP addresses with your own.

#### Ansible inventory

Set each server’s `ezproxy_ip` to the local pool-member address that EZproxy should listen on. The role’s default listener address is loopback, so set a reachable address for each pool member. Add more servers under the same inventory group as needed.

```yaml
# inventory/hosts.yml
all:
  children:
    ezproxy:
      hosts:
        proxy1.uni.edu:
          ezproxy_ip: "192.0.2.51"
        proxy2.uni.edu:
          ezproxy_ip: "192.0.2.52"
```

Ansible connects to each inventory hostname by default. If SSH uses a different address or hostname, set `ansible_host` on that entry.

```yaml
# inventory/group_vars/ezproxy/main.yml
ezproxy_url: "proxy.uni.edu"
ezproxy_port_http: 80
ezproxy_port_https: 443

ezproxy_f5_enabled: true
ezproxy_f5_proxy_addresses:
  - "192.0.2.10"
  - "192.0.2.11"
```

Both backends use the public hostname in `ezproxy_url`. The two addresses under `ezproxy_f5_proxy_addresses` are example **BIG-IP backend source IPs**, such as self or SNAT IPs. Use the individual IPv4 or IPv6 addresses that EZproxy sees as connection sources, including addresses used during failover. The role accepts literal IP addresses for this list. The pool-member addresses belong in `ezproxy_ip`.

#### BIG-IP and DNS

1. Configure the HTTPS virtual server for `proxy.uni.edu:443` with pool members `192.0.2.51:443` and `192.0.2.52:443`. Keep public and backend listener ports aligned for traffic sent to EZproxy.
2. Point `proxy.uni.edu` and wildcard DNS `*.proxy.uni.edu` to the public virtual IP. Install a certificate with both names as SANs on the BIG-IP **Client SSL** profile. For proxy-by-hostname URLs, the wildcard covers one label, such as `www-jstor-org.proxy.uni.edu`. If needed, add `HttpsHyphens` to the existing `ezproxy_options` list to generate that hostname form.
3. Configure the **Server SSL** profile to re-encrypt traffic and validate the certificates presented by the EZproxy backends. Preserve the original HTTP `Host` header and overwrite `X-Forwarded-For` with the actual client IP. EZproxy trusts that header from the listed BIG-IP source IPs.
4. Configure BIG-IP to keep each session on a single backend, for example with source-address persistence shared across the virtual servers used by that session. Normal EZproxy login cookies remain in use. BIG-IP routing requires no `ExtraLoginCookie`.
5. Restrict direct access to the backend listener ports to BIG-IP. If administrators need per-node access to EZproxy’s `/admin` page, deny management endpoints on the public virtual server and provide a private management path to each node, restricted to the management network or admin VPN. Keep EZproxy administrator authentication enabled.

For **TCP passthrough with client source IP preservation**, leave `ezproxy_f5_proxy_addresses: []`. EZproxy terminates TLS and uses the connection source IP.

### Directories and files

| Variable | Description | Default |
|----------|-------------|---------|
| `ezproxy_install_dir` | Install directory | `/opt/ezproxy` |
| `ezproxy_log_dir` | Log directory | `/var/log/ezproxy` |
| `ezproxy_pid_file` | PID file path | `/var/run/ezproxy.pid` |
| `ezproxy_user` | System user | `ezproxy` |

### Binary

| Variable | Description | Default |
|----------|-------------|---------|
| `ezproxy_bin_url` | Binary download URL | OCLC URL |
| `ezproxy_sha_url` | SHA256 checksum URL | OCLC URL |
| `ezproxy_sha256` | Expected SHA256 (empty = auto-fetch) | `""` |

### Authentication

| Variable | Description | Default |
|----------|-------------|---------|
| `ezproxy_wskey` | OCLC WSKey (encrypt with Ansible Vault) | `""` |
| `ezproxy_wskey_update` | Force WSKey update | `false` |
| `ezproxy_admin_users` | Local admin accounts (list) | `[]` |
| `ezproxy_cas_enabled` | Enable CAS authentication | `false` |
| `ezproxy_cas_login_url` | CAS login URL | `https://cas.example.com/cas/login` |
| `ezproxy_cas_service_validate_url` | CAS validation URL | `https://cas.example.com/cas/serviceValidate` |

### Shibboleth (SAML 2.0)

Set these variables in the `ezproxy` inventory group to enable Shibboleth:

```yaml
ezproxy_shibboleth_enabled: true
ezproxy_shibboleth_idp_url: "https://idp.example.org/idp/shibboleth"
ezproxy_shibboleth_metadata_url: "https://idp.example.org/idp/metadata"
ezproxy_shibboleth_sp_entity_id: "https://ezproxy.example.com/shibboleth"
ezproxy_shibboleth_login_attributes:
  - "urn:oid:1.3.6.1.4.1.5923.1.1.1.6"  # eduPersonPrincipalName
  - "urn:oid:0.9.2342.19200300.100.1.1"  # uid
```

Use the exact issuer entity ID from the IdP metadata for `ezproxy_shibboleth_idp_url`. It can differ from both the metadata URL and the SSO endpoint. Register EZproxy's SP metadata with the IdP and configure the IdP to issue signed SAML assertions for that SP. EZproxy needs working HTTPS and access to the metadata URL.

EZproxy uses the first nonempty configured attribute as its login log identifier and denies assertions without one. To add or prioritize attributes, supply an ordered list of their SAML `Name` values. The IdP must release those attributes to EZproxy. The list above is the default.

#### Logging a SAML attribute for statistics

Enable this option to log the organizational units released by your IdP. To log another attribute, set its SAML `Name` in `ezproxy_shibboleth_log_groups_attribute`.

```yaml
ezproxy_shibboleth_log_groups: true
ezproxy_shibboleth_log_groups_attribute: "urn:mace:dir:attribute-def:ou"
ezproxy_shibboleth_log_groups_max_values: 5
```

At login, EZproxy counts the attribute values and stores the first five in `session:shibgroups` in the order received. A missing attribute leaves the field empty. A single value appears as received, and multiple values are separated by `|`, for example `"Faculty of Engineering|University Library"`.

Set `ezproxy_shibboleth_log_groups_max_values` to a positive integer to change the limit. The role generates one conditional lookup per value and omits any values beyond the limit.

The role appends `"%{session:shibgroups}e"` to both `LogFormat` and `LogSPU` unless `ezproxy_log_format` already contains the field. The attribute is optional and has no effect on access. Shibboleth sessions keep `Default`, and the role leaves database group rules unchanged.

**Upgrading** — Remove `ezproxy_shibboleth_log_group_map` from your inventory. Logs can now include values absent from the old map. If you added `%{ezproxy-groups}i` to a custom format for these statistics, replace it with `%{session:shibgroups}e`.

### EZproxy options

| Variable | Description | Default |
|----------|-------------|---------|
| `ezproxy_options` | List of `Option` directives | `[ProxyByHostname, SafariCookiePatch, ...]` |
| `ezproxy_max_lifetime` | Max session lifetime (minutes) | `120` |
| `ezproxy_max_sessions` | Max concurrent sessions | `500` |
| `ezproxy_max_virtual_hosts` | Max virtual hosts | `2800` |

### Audit and security

| Variable | Description | Default |
|----------|-------------|---------|
| `ezproxy_audit` | Audit level | `Most` |
| `ezproxy_audit_purge` | Audit purge (days) | `7` |
| `ezproxy_intruder_ip_attempts` | IP intrusion detection settings | `-interval=5 -expires=15 20` |
| `ezproxy_intruder_user_attempts` | User intrusion detection settings | `-interval=5 -expires=15 10` |
| `ezproxy_usage_limit` | Usage limit settings | `-enforce -interval=15 -expires=120 -MB=300 Global` |

### Logs

| Variable | Description | Default |
|----------|-------------|---------|
| `ezproxy_log_format` | Log format string | `%h %l %u %t "%r" %s %b` |
| `ezproxy_log_filters` | List of log filter patterns | `[*.gif*, *.jpg*, *.png*, *.ico*, *robots.txt*]` |

### Stanzas

| Variable | Description | Default |
|----------|-------------|---------|
| `ezproxy_stanzas_dir` | Path to stanza files on the Ansible control node | `""` |
| `ezproxy_includefiles` | List of stanza filenames to include in `config.txt` | `[]` |

> **Note:** This role does not ship any stanza files. You must provide your own stanza files and point `ezproxy_stanzas_dir` to the directory containing them. Stanzas for most vendors are available on the [OCLC stanza database](https://help.oclc.org/Library_Management/EZproxy/Database_stanzas).

## Usage

### 1. Install the role

```bash
ansible-galaxy install gmanaud.ezproxy
```

### 2. Prepare your inventory

Copy the example inventory and adapt it:

```bash
cp -r examples/inventory/ inventories/production/
```

Edit `inventories/production/hosts.yml` and `inventories/production/group_vars/ezproxy/main.yml` with your values.

### 3. Prepare your stanzas

Create a directory for your stanza files and download the ones you need from the [OCLC stanza database](https://help.oclc.org/Library_Management/EZproxy/Database_stanzas):

```bash
mkdir stanzas/
# Download/create your stanza files in this directory
```

Then configure the variables in your inventory:

```yaml
ezproxy_stanzas_dir: "{{ playbook_dir }}/stanzas"
ezproxy_includefiles:
  - "jstor.txt"
  - "springerlink.txt"
  - "sciencedirect.txt"
```

### 4. Encrypt sensitive data

Use Ansible Vault to protect your WSKey and passwords:

```bash
# Encrypt the WSKey
ansible-vault encrypt_string --prompt --name ezproxy_wskey

# Encrypt an admin password
ansible-vault encrypt_string --prompt --name vault_ezproxy_admin_password
```

### 5. Create a playbook

```yaml
---
- name: EZproxy
  hosts: ezproxy
  become: true
  roles:
    - gmanaud.ezproxy
```

### 6. Run the playbook

```bash
ansible-playbook -i inventories/production/hosts.yml playbook.yml --ask-vault-pass
```

## Updating EZproxy

The role compares the SHA256 checksum of the installed binary with the available version:

- If `ezproxy_sha256` is set, this value is used as reference.
- Otherwise, the checksum is fetched automatically from `ezproxy_sha_url`.
- If the checksum differs, the role downloads and verifies the new binary before stopping EZproxy. It then replaces the binary and restores the service.

Simply re-run the playbook to trigger the update.

## License

[EUPL-1.2](LICENSE)

## Author

[gmanaud](https://galaxy.ansible.com/ui/standalone/roles/gmanaud/ezproxy/)

## Documentation

- [EZproxy official documentation (OCLC)](https://help.oclc.org/Library_Management/EZproxy)
- [Stanzas by vendor](https://help.oclc.org/Library_Management/EZproxy/Database_stanzas)
- [Install and update](https://help.oclc.org/Library_Management/EZproxy/Install_and_update_EZproxy)
- [config.txt directives](https://help.oclc.org/Library_Management/EZproxy/Configure_resources)
