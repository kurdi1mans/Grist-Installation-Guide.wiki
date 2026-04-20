# 1- SSH setup
## 1.1 - Update all packages using the below command
```
sudo apt update
```
## 1.2 - Upgrade all packages using the below command
```
sudo apt upgrade -y
```
## 1.3 - Enable SSH by running
```
sudo systemctl enable --now ssh
```
## 1.4 - check if SSH is enable through the below command
```
systemctl status ssh
```
<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/d6696df1-90dd-41ee-9ef1-ae5cdac17e0a" />

## 1.5 - Now we need to change the SSH port for better security
# 2- 