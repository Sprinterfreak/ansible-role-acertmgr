Ansible Galaxy Role: saenet.acertmgr
===

[Acertmgr](https://github.com/moepman/acertmgr) is **a** light weigt Letsencrypt compatible **certmgr** which properly supports dns challenge through RFC2136 in DNS alias mode.

This role is about to deploy and maintain apt sources and acertmgr base configuration on Debian based servers

### Compatibility

This role aims to be compatible with

Ubuntu
  - Jammy
  - Noble
  - Resolute

Debian
  - Bookworm
  - Trixie

### Usage

**Install via CLI**

```bash
ansible-galaxy install git+https://git.binary-kitchen.de/sprinterfreak/ansible-role-acertmgr.git,main
```

**Install via requirements.yml**

Set Your version, use main for latest release

```yaml
roles:
  - name: saenet.acertmgr
    src: git+https://git.binary-kitchen.de/sprinterfreak/ansible-role-acertmgr
    version: 0.9.1
```

**Run tests**

Tests require Docker.  
Remember passing required variables, since theese are required to fail if not set. User the `--diff` option for more verbose output of what is actually being done.

```bash
molecule test -- \
    -e acertmgr_admin_email=ci@localhost \
    -e acertmgr_mode=dns \
    --diff
```

#### Configuration

Variables always required from inventory:

  * acertmgr_admin_email - email for letsencrypt notifications
  * acertmgr_mode - acertmgr operation mode (dns, webdir)

Missing a required variable intentionally fails playbook execution.

This role populates the environmental skeleton config in */etc/acertmgr/acertmgr.conf*.
It does not handle domain configuration in any other */etc/acertmgr/\*.conf* file.

**Example group_vars**

For dns nsupdate mode

```yaml
acertmgr_mode: dns
acertmgr_nsupdate_server: 'rfc2136.provider.tld'
acertmgr_dns_updatedomain: '_acme-challenge.rfc2136.provider.tld'

# Theese values should go into a vault
acertmgr_nsupdate_keyname: 'acertmgr.'
acertmgr_nsupdate_keyvalue: '<base64 key>'
acertmgr_nsupdate_keyalgorithm: 'hmac-sha512'
```

This should install the debian repo for acertmgr and enroll a baseline configuration to /etc/acertmgr/acertmgr.conf

For this You have to have a RFC2136 capable authoritative dns server. Generate and enable the update key and set the vault vars accordingly. Also make shure the verify_server is reachable from all hosts where You deploy acertmgr.

If optional `acertmgr_dns_updatedomain` is set, acertmgr will be configured for dns alias mode. This is usefull if You want the challenges to a separate nameserver. This allows use of dns challenge mode even if Your main nameserver does not support nsupdate (rfc2136). To use this create a CNAME on `_acme-challenge IN CNAME updatedomain.otherzone.tld.` and set `acertmgr_dns_updatedomain: 'updatedomain.otherzone.tld'`.

For webdir mode

```yaml
acertmgr_mode: webdir
acertmgr_webdir: /var/www/html/.well-known
```

**Example override repo url**

```yaml
acertmgr_apt_repository_url: http://mirror.niedermayr.net/acertmgr
acertmgr_apt_repository_key_asc: |
  -----BEGIN PGP PUBLIC KEY BLOCK-----

  mDMEajfnVhYJKwYBBAHaRw8BAQdAlaX4cfAuBFrUGUWFzo8IYOy+VRJJeYL7embh
  KvkRyum0Sk5pZWRlcm1heXIgSVQgR21iSCBBUFQgUmVwb3NpdG9yeSBTaWduaW5n
  IDxhZG1pbitwYWNrYWdpbmdAbmllZGVybWF5ci5uZXQ+iJkEExYKAEEWIQRz02TY
  y19X7BXL4nEjM4r5D1hzxwUCajfnVgIbAwUJBaOagAULCQgHAgIiAgYVCgkICwIE
  FgIDAQIeBwIXgAAKCRAjM4r5D1hzx0c6AQDhx4If7z+72mYZhYpskgPpYCgZKT1/
  k9o+K8flUx/CdAEA3e0wnW/lVjt4OgQMWleZn7iClIUhSK+My7zl47FKIQU=
  =0hck
  -----END PGP PUBLIC KEY BLOCK-----
```

### Requirements

Ansible >= 2.20  
ansible-galaxy

### Disclaimer

Use at Your own risk. It works for me, but that does not mean it does what You expect unless You reviewed the tasks it does before executing it.

Use the provided mirror.niedermayr.net at Your own risk. At this point it only serves the package, best effort, as proof of concept unless the upstream project provides it's own or python3-acertmgr gets adopted at debian upstream.

### License

MIT