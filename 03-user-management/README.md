# User Management in Kali Linux

## 1. Introduction to User Management

Kali Linux is a Debian-based, multi-user Linux operating system. User management allows administrators to create, modify, delete, and control user accounts and permissions.

It is important for:
- Controlling system access.
- Managing user permissions.
- Improving system security.
- Providing administrative privileges.

### Important User Management Files

| File | Description |
|---|---|
| `/etc/passwd` | Stores user account information. |
| `/etc/shadow` | Stores password hashes and password expiry information. |
| `/etc/group` | Stores group information. |
| `/etc/gshadow` | Stores secure group information. |

To view user information:

```bash
cat /etc/passwd
```

To view group information:

```bash
cat /etc/group
```

To view your current username:

```bash
whoami
```

To view logged-in users:

```bash
who
```

---

## 2. Creating Users

### Create a New User

```bash
sudo useradd username
```

### Create a User with a Home Directory

```bash
sudo useradd -m username
```

### Create a User with Bash Shell

```bash
sudo useradd -m -s /bin/bash username
```

### Set User Password

```bash
sudo passwd username
```

**Recommended:** Use `adduser` in Kali Linux for interactive user creation.

```bash
sudo adduser username
```

This automatically creates the home directory, assigns a shell, and prompts you to set a password.

---

## 3. Modifying Users

The `usermod` command is used to modify existing user accounts.

### Change Username

```bash
sudo usermod -l newname oldname
```

### Change Home Directory

```bash
sudo usermod -d /new/home -m username
```

### Change Default Shell

```bash
sudo usermod -s /bin/zsh username
```

### Add User to a Group

```bash
sudo usermod -aG groupname username
```

**Important:** Always use `-aG` when adding supplementary groups. Without `-a`, existing supplementary group memberships may be replaced.

---

## 4. Managing User Passwords

### Change Password

```bash
sudo passwd username
```

### Lock a User Account

```bash
sudo passwd -l username
```

### Unlock a User Account

```bash
sudo passwd -u username
```

### Set Password Expiration

Set the maximum password age to 90 days:

```bash
sudo chage -M 90 username
```

### View Password Expiration Details

```bash
sudo chage -l username
```

---

## 5. Deleting Users

### Delete a User (Keep Home Directory)

```bash
sudo userdel username
```

### Delete a User Along with Home Directory

```bash
sudo userdel -r username
```

**Warning:** The `-r` option removes the user's home directory and mail spool. Check for important files before deleting an account.

---

## 6. Group Management

Groups allow multiple users to share permissions and access to resources.

### Create a Group

```bash
sudo groupadd groupname
```

### Add User to a Group

```bash
sudo usermod -aG groupname username
```

### View User Groups

```bash
groups username
```

### View Your Current Groups

```bash
groups
```

### Change Primary Group

```bash
sudo usermod -g groupname username
```

### Delete a Group

```bash
sudo groupdel groupname
```

---

## 7. Sudo Privileges in Kali Linux

Kali Linux uses the `sudo` group to provide administrative privileges.

### Add a User to the Sudo Group

```bash
sudo usermod -aG sudo username
```

Log out and log back in for the new group membership to take effect.

### Check Sudo Permissions

```bash
sudo -l
```

### Execute Commands with Root Privileges

```bash
sudo command
```

Example:

```bash
sudo apt update
```

### Switch to Root User

```bash
sudo -i
```

### Set Root Password (If Required)

```bash
sudo passwd root
```

---

## 8. Practical Lab: User Management

Try these commands in your Kali Linux virtual machine.

**Step 1: Create a new user**

```bash
sudo adduser student
```

**Step 2: Check the user**

```bash
id student
```

**Step 3: Create a new group**

```bash
sudo groupadd pentesters
```

**Step 4: Add the user to the group**

```bash
sudo usermod -aG pentesters student
```

**Step 5: Verify group membership**

```bash
groups student
```

**Step 6: Give the user sudo access**

```bash
sudo usermod -aG sudo student
```

**Step 7: Verify user information**

```bash
id student
```

**Step 8: Delete the test user when finished**

```bash
sudo userdel -r student
```

**Step 9: Delete the test group**

```bash
sudo groupdel pentesters
```

---

## Key Takeaways

- `adduser` – Create a new user interactively.
- `useradd` – Create a user account.
- `passwd` – Manage user passwords.
- `usermod` – Modify user accounts.
- `userdel` – Delete user accounts.
- `groupadd` – Create groups.
- `groupdel` – Delete groups.
- `groups` – View group memberships.
- `id` – Display user and group IDs.
- `sudo` – Execute commands with elevated privileges.
- `chage` – Manage password expiration.

**Practice these commands regularly to understand Linux user and permission management.**
