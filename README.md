# Systems and Network Automation — Ansible

Academic lab · Collège de Maisonneuve · Fall 2026

This project automates Nginx configuration on Debian and AlmaLinux and Cisco IOS router configuration using Ansible, reusable roles, Jinja2 templates and Vault.

## Architecture
```mermaid
flowchart LR
 A[Debian / Ansible controller] --> B[Local Nginx]
 A --> C[AlmaLinux / Nginx]
 A --> D[Cisco IOS R1]
 A --> E[Cisco IOS R2]
```

The original lab uses four machines and private lab addresses in `inventaire`. Both web hosts are configured for two sites on ports 8008 and 8009. Router configurations are generated from host variables, backed up and applied via separate playbooks.

## Setup and execution
Use only an isolated, authorized lab. Install Ansible and the collections in `requirements.yml`; review and adjust inventory, host variables and templates for your environment.

```bash
ansible-galaxy collection install -r requirements.yml
cp group_vars/routeurs/vault.yml.example group_vars/routeurs/vault.yml
# Replace example placeholders locally, then encrypt:
ansible-vault encrypt group_vars/routeurs/vault.yml --ask-vault-pass
ansible-playbook site.yml --ask-vault-pass
ansible-playbook reseau.yml --ask-vault-pass
ansible-playbook verifier.yml --ask-vault-pass
```

New generated configurations and raw backups are stored in ignored `.local-lab/` directories with restricted directory permissions. Previously tracked examples remain historical. Review network changes before applying them: changes may interrupt connectivity. The router backup files are sanitized and must not be used verbatim for restoration. Use original, secure local backups and console access for recovery.

## Repository contents
- `roles/serveur_web/`: reusable Nginx role.
- `host_vars/`, `group_vars/`: lab configuration.
- `templates/routeur.j2`: Cisco configuration template.
- `site.yml`: web deployment.
- `reseau.yml`: backup and configuration orchestration.
- `verifier.yml`: HTTP and router interface assertions.
- `genere/`, `sauvegardes/`: historical generated configuration and sanitized backups.
- [Original lab notes](docs/lab-notes-fr.md): French documentation.

## Validation and limitations
The academic project included web deployment, router backup/configuration and connectivity verification. The verification playbook checks HTTP 200 responses and expected up/up router interfaces. Independent execution logs and a repeat-run idempotence result are not yet published; no fresh execution was performed during this portfolio revision.

Keep Vault credentials and any password file local. Verify SSH host identity. Do not publish live device configurations or unredacted backups. The revised setup instructions have not been rerun. Portfolio documentation edited with AI assistance.

## Related academic case studies

Additional independent labs, documented separately from this repository's original project:

- [Proxmox VE — High Availability Cluster](https://github.com/samy1231353235/proxmox-high-availability-cluster)
- [Infrastructure Monitoring — Prometheus, Grafana and Nagios](https://github.com/samy1231353235/infrastructure-monitoring-stack)
- [Defensive Network Traffic and File Integrity Analysis](https://github.com/samy1231353235/cybersecurity-lab-assessments)
