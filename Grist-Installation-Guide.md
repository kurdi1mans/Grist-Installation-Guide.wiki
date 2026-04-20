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

## 1.5 - Change the SSH port
The default port for SSH is port 22. It needs to be changed to something else to make hacking into the server more difficult.
## Go to /etc/ssh/sshd_config and change the port
```
sudo nano /etc/ssh/sshd_config
```
<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/3f734b54-8fce-4eb1-9698-602165376266" />

## Uncomment the line for the port and change the port number to something else entirely (e.g. 50983)

## restart the whole server for the change to take effect
```
systemctl status ssh
```

## firewall setup

sudo ufw enable


sudo ufw limit 50983/tcp


## Docker installation or something else
