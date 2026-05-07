# Destroy Role for Ubuntu Server/Desktop 24.04

This role cleans up machine references used by SSH trust and signing workflows.

#
### 1. Run the Destroy Playbook

Execute the following command in the terminal of the **target VM**:

```bash
ansible-playbook destroy.yml
ansible-playbook destroy.yml -e "inventory_hosts=desktop"
```

### 2. Tasks Performed

### SSH Trust Cleanup
- Removes the target machine fingerprint from the delegated **known_hosts** file.
- Removes the machine temporary signed-key directory on the **SSH signer host**.

[Go Back](../../README.md)

#
### Created by:

1. Luciano Sampaio.
