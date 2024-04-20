### Standardized Process for Disabling User Accounts

1. **Identify the User Account:**
   - Verify the user account details and ensure that the correct account is targeted for disabling.

2. **Notify the User (Optional):**
   - If company policy requires, notify the user about the account disabling process.

3. **Lock the User Account:**
   - Use the `usermod` command to lock the user account, preventing password-based logins.

4. **Disable SSH Key Access:**
   - Remove the user's SSH public key from the `authorized_keys` file to prevent key-based logins.

5. **Change the User's Shell:**
   - Change the user's shell to `/usr/sbin/nologin` to prevent any type of login.

6. **Document the Action:**
   - Update the company's user management system or records to reflect the change in account status.

7. **Audit:**
   - Perform a system audit to ensure the account has been disabled correctly.

### Automation Scripts

**Lock User Account Script:**
```bash
#!/bin/bash
# Script to lock a user account

USERNAME="$1"

# Lock the user account
usermod -L "$USERNAME"

# Remove SSH public key
sed -i "/$USERNAME/d" ~/.ssh/authorized_keys

# Change the user's shell to nologin
usermod -s /usr/sbin/nologin "$USERNAME"

# Log the action
echo "Account for $USERNAME has been disabled on $(date)" >> /var/log/user_management.log
```

**Usage:**
```bash
sudo ./disable_user.sh username
```

**Audit Script:**
```bash
#!/bin/bash
# Script to audit the disabling of a user account

USERNAME="$1"

# Check if the user account is locked
LOCK_STATUS=$(passwd -S "$USERNAME" | awk '{print $2}')

# Check if the user's shell is nologin
SHELL_STATUS=$(grep "$USERNAME" /etc/passwd | cut -d: -f7)

if [[ "$LOCK_STATUS" == "L" && "$SHELL_STATUS" == "/usr/sbin/nologin" ]]; then
    echo "Account for $USERNAME is properly disabled."
else
    echo "Account for $USERNAME is NOT properly disabled."
fi
```

**Usage:**
```bash
sudo ./audit_user.sh username
```

Make sure to save these scripts as `disable_user.sh` and `audit_user.sh` respectively, give them executable permissions using `chmod +x`, and run them with root privileges.

