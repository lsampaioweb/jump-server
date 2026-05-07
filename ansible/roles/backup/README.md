# Backup Role for Ubuntu Server/Desktop 24.04

This role runs baseline package maintenance used by the backup workflow.

#
### 1. Run the Backup Playbook

Execute the following command in the target machine:

```bash
ansible-playbook backup.yml
ansible-playbook backup.yml -e "inventory_hosts=desktop"
```

### 2. Tasks Performed

- Updates the package cache.
- Performs a safe package upgrade.

[Go Back](../../README.md)

#
### Created by:

1. Luciano Sampaio.
