# Lab 9.1 - Jump Box

# Project 2 - VPN Solution

**Assignment:** Tanisha, a remote sysadmin was hired to the org. Tanisha needs access to our sensitive systems via MGMT02. We need to provide a VPN solution to provide secure access that features multiple authentication steps.

The VPN server will be deployed on jump. Our group has decided to use Wireguard for our VPN solution. 

### Edge02 Firewall Config
```
# nat destination rule 30 used for WireGuard client to jump forwarding
set nat destination rule 30 inbound-interface eth0
set nat destination rule 30 destination port 51830
set nat destination rule 30 protocol udp
set nat rule 30 translation address 172.16.50.4
set nat destination rule 30 translation port 51830
set nat destination rule 30 description "WG client to Jump forwarding"

# Temporary network access for jump to download WireGuard server
set firewall name DMZ-to-WAN rule 99 action accept
```

### MGMT02 Firewall Config
```
# This firewall rule allows 
set firewall name LAN-to-MGMT rule 10 action accept
 