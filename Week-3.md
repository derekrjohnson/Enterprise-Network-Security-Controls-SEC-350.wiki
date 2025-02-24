# Lab 3.1 - Segmentation

### PowerShell Network Setup
```
# Setting static ipv4 address
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.100 -PrefixLength 24 -DefaultGateway 192.168.1.1

# Set dns server
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("8.8.8.8","8.8.4.4")

# Define $Password
$Password = ConvertTo-SecureString "<password>" -AsPlainText -Force

# New-LocalUser
New-LocalUser -Name "derek" -Password $Password

# Add-LocalGroupMember
Add-LocalGroupMember -Group "Administrators" -Member "derek"

# Change hostname
Rename-Computer -NewName "New-ComputerName" -Force

# Restart system
Restart-Computer -Force
```

**Netplan on Ubuntu**

```
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      addresses:
        - <address>
      routes:
        - to: default
          via: <default gateway>
      nameservers:
        addresses:
          - <dns server>
```

### fw01-derek configuration
[fw01-derek](https://github.com/derekrjohnson/Enterprise-Network-Security-Controls-SEC-350/blob/main/Week-3/fw01/fw01-config.txt)

### fw-mgmt configuration
[fw-mgmt](https://github.com/derekrjohnson/Enterprise-Network-Security-Controls-SEC-350/blob/main/Week-3/fw-mgmt/fw-mgmt-config.txt)

# Lab 3.2 - Wazuh

user: admin
password: w?.LZZnrwpPcli1c8.LagJPtOD.zR8Ic
**Server Installation**
`curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`

**Agent Installation**
`From the drop down navigate to Agents --> Deploy new agent --> Enter your system information and run the two commands it gives you.`

**Agent file structure**
![image](https://github.com/user-attachments/assets/14107734-4fcc-48f0-a3c1-045bde5141fa)
![image](https://github.com/user-attachments/assets/ee7e388c-39e4-4f50-a629-8a4faa3e8929)
![image](https://github.com/user-attachments/assets/b214ff88-4772-4b73-ad51-269955ff1e5e)
![image](https://github.com/user-attachments/assets/315a1fe4-a944-4125-9d51-0e55dd532b10)

