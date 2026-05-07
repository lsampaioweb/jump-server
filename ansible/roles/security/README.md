# Apply Security Controls on Ubuntu Server/Desktop 24.04

This role applies baseline security controls on an **Ubuntu Server/Desktop 24.04** machine using a control-dispatch structure.

#
### 1. Run the Security Playbook

Execute the following command in the target machine:

```bash
ansible-playbook security.yml
ansible-playbook security.yml -e "inventory_hosts=desktop"
```

### 2. Tasks Performed

- Imports security controls from dedicated files under `tasks/controls/<id>/main.yml`.
- Applies control `1001` to enable unattended security updates.
- Applies control `1002` to enforce baseline kernel network hardening settings.

[Go Back](../../README.md)

#
### Created by:

1. Luciano Sampaio.
