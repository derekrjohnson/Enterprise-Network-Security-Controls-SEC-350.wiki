### IP Route
```
ip route show
delete route <ip>
```

### Port forwarding nat destination rule 10
![image](https://github.com/user-attachments/assets/dc7dd110-046d-47a8-8593-bbec93d8c2ca)

### add a password-less user
```
sudo useradd -m <user>
sudo passwd -d <user>
```
**In /etc/ssh/ssh_config**
```
PermitEmptyPasswords yes
```
```
sudo systemctl restart sshd
```

### creating ssh key pair
```
ssh-keygen
```
**Save to desired location and with no password when prompted**

### Port forward tcp/22 -> jump
![image](https://github.com/user-attachments/assets/f4ec6a16-6d4b-4cc7-a3bf-6e21f2aa1d8b)

### Agent installation on jump
![image](https://github.com/user-attachments/assets/d9f7864e-8eca-4b96-a977-e9d9a772f59a)

### clbin to get public key on log01-derek
```
cat /home/derek/.ssh/id_rsa.pub | curl -F 'clbin=<-' https://clbin.com
```
<p>
This makes a new webpage on clbin with the contents of the public key so that you can curl it to your jump box.
</p>
**After a certain period of time your clbin webpage expires**
