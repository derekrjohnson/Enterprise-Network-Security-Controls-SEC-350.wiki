# Lab 2.1 - Standardizing on Time zone
### Deliverable 1
![{F929FB66-A75F-449D-9488-AC8E1EDB53FD}](https://github.com/user-attachments/assets/0ccaa0c7-397d-4c68-8775-9d750d01f98c)
### Deliverable 2
![{F85CBD6D-E00D-488F-B664-CE535F49B4B7}](https://github.com/user-attachments/assets/bd24a697-2799-4e65-9490-e6b5a3f451f9)
### Deliverable 3
![{F75116E2-8D26-4DB1-BDE4-F7F581E18B3C}](https://github.com/user-attachments/assets/6a11e9e6-f62c-445b-a178-dd20931d9902)
### Deliverable 4
Timestamps for syslog are configured in /etc/rsyslog.conf. Usually there is a line that tells syslog to use the default timestamp format and this needs to be commented it out for the service to use high precision time stamps that also include the year. logger -t test is a great way to show the updated timestamp as seen in two of the screenshots above. For the first screenshot I just showed the most recent log with the new updated timestamp.

# Lab 2.2 - Syslog Organization on Log01

### Change VyOS Password
```
# set the password
set system login user [username] authentication plaintext-password [password]
```

### Configure ssh key based auth
```
# create pair
ssh-keygen

# send the pub key to the server 
ssh-copy-id [username]@[ip]
```

### Forward authentication events from rsyslog client to server
```
sudo nano /etc/rsyslog.d/sec350-client.conf

# add these lines
user.notice @17s.16.50.5
authpriv.* @172.16.50.5
```

### Forwarding auth events from vyos
```
# VyOS Configuration
configure
set system syslog host 172.16.50.5 facility authpriv level info
commit
save
```