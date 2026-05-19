## 1. SSH to the server
Use SSH to login to the server over the `gristadmin` user.

## 2. Switch to `grist` user
Once Logged in, switch to the `grist` user by running the command `sudo -iu grist`

## 3. Copy Certificate and key for HTTPs configuration to the server
```
scp /path/to/local/file.txt username@remote_host:/path/to/remote/directory/
```

## 3. Change the bootstarp script below and run it in the terminal
```
USERNAME=grist_administrator \
PASSWORD=password_here \
DEFAULT_EMAIL=admin.email@example.com \
GRIST_DOMAIN=domain_name_here \
bootstrap-environment && docker compose up
```