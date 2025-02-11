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