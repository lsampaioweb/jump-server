# Restore Role for Ubuntu Server/Desktop 24.04

This role currently runs baseline package maintenance used by the restore workflow.

#
### 1. Run the Restore Playbook

Execute the following command in the terminal of the **target VM**:

```bash
ansible-playbook restore.yml
ansible-playbook restore.yml -e "inventory_hosts=desktop"
```

### 2. Tasks Performed

- Updates the package cache.
- Performs a safe package upgrade.

[Go Back](../../README.md)

#
### Created by:

1. Luciano Sampaio.
