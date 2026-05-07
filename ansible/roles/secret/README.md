# Configure Secret Manager on Ubuntu Server/Desktop 24.04

This role configures **GNOME Keyring** integration on an **Ubuntu Server/Desktop 24.04** machine after the target user account has been created.

#
### 1. Run the Secret Playbook

Execute the following command in the target machine:

```bash
ansible-playbook secret.yml
ansible-playbook secret.yml -e "inventory_hosts=desktop"
```

### 2. Tasks Performed

- Installs packages required for **GNOME Keyring** and `secret-tool`.
- Configures **PAM** so the keyring can unlock during SSH-based logins.
- Adds the keyring helper function to the target user's shell profile.

[Go Back](../../README.md)

#
### Created by:

1. Luciano Sampaio.
