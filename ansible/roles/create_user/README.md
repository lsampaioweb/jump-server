# Create a User on Ubuntu Server/Desktop 24.04

This role creates a **local user account** on an **Ubuntu Server/Desktop 24.04** with optional **sudo privileges**.

#
### 1. Run the User Creation Playbook

Execute the following command in the terminal of the **target machine**:

```bash
ansible-playbook create_user.yml
```

```bash
ansible-playbook create_user.yml -e "inventory_hosts=desktop"
```

### 2. Tasks Performed

### Creating a User Account
- Creates a **local user account** using a **hashed password**.
- Adds the user to the **sudo** group when sudo privileges are requested.
- Creates a **sudoers** rule with password-less sudo when `sudo_privilege: true`.

[Go Back](../../README.md)

#
### Created by:

1. Luciano Sampaio.
