# Lab 4.1 - Network Firewalls 1

![{8BB56EE8-4133-450C-9572-CE44C8BE00B2}](https://github.com/user-attachments/assets/ce263873-bc9e-4063-9d69-dc150a5fafe9)

### fw
```
# DMZ to LAN
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log

# Rule 1: This allows established and related connections back from LAN to DMZ
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'
set firewall name DMZ-to-LAN rule 1 state related 'enable'

# Rule 10: Wazuh agent communications with wazuh server
set firewall name DMZ-to-LAN rule 10 action 'accept'
set firewall name DMZ-to-LAN rule 10 description 'Wazuh agent communications with wazuh server'
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 10 destination port '1514,1515'
set firewall name DMZ-to-LAN rule 10 protocol 'tcp'
set firewall name DMZ-to-LAN rule 30 action 'accept'
set firewall name DMZ-to-LAN rule 30 description 'Allow established connections back into LAN'
set firewall name DMZ-to-LAN rule 30 state established 'enable'

# DMZ to LAN
set firewall name DMZ-to-WAN default-action 'drop'
set firewall name DMZ-to-WAN enable-default-log

# Rule 1: This allows established and related connections back from WAN to DMZ
set firewall name DMZ-to-WAN rule 1 action 'accept'
set firewall name DMZ-to-WAN rule 1 state established 'enable'

# LAN to DMZ
set firewall name LAN-to-DMZ default-action 'drop'
set firewall name LAN-to-DMZ enable-default-log

# Rule 1: This allows established and related connections back from DMZ to LAN
set firewall name LAN-to-DMZ rule 1 action 'accept'
set firewall name LAN-to-DMZ rule 1 state established 'enable'

# Rule 10: Allow HTTP from wks01 to web01
set firewall name LAN-to-DMZ rule 10 action 'accept'
set firewall name LAN-to-DMZ rule 10 description 'Allow HTTP from wks01 to web01'
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name LAN-to-DMZ rule 10 destination port '80'
set firewall name LAN-to-DMZ rule 10 protocol 'tcp'

**PENDING DELETE:** set firewall name LAN-to-DMZ rule 10 source

# Rule 20: Allow ssh from mgmt01 to dmz
set firewall name LAN-to-DMZ rule 20 action 'accept'
set firewall name LAN-to-DMZ rule 20 description 'Allow ssh from mgmt01 to dmz'
set firewall name LAN-to-DMZ rule 20 destination port '22'
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'
set firewall name LAN-to-WAN default-action 'drop'
set firewall name LAN-to-WAN enable-default-log

PENDING DELETE: set firewall name LAN-to-WAN rule 1 action 'accept'

# WAN to DMZ
set firewall name WAN-to-DMZ default-action 'drop'
set firewall name WAN-to-DMZ enable-default-log

# Rule 10: Allow HTTP from WAN to DMZ
set firewall name WAN-to-DMZ rule 10 action 'accept'
set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name WAN-to-DMZ rule 10 destination port '80'
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'
set firewall name WAN-to-LAN default-action 'drop'
set firewall name WAN-to-LAN enable-default-log

# Rule 1: Allow connections from LAN to WAN back in
set firewall name WAN-to-LAN rule 1 action 'accept'
set firewall name WAN-to-LAN rule 1 description 'Allow connections from LAN to WAN back in'
set firewall name WAN-to-LAN rule 1 state established 'enable'
set firewall name WAN-to-LAN rule 1 state related 'enable'

# Set interfaces to proper addresses for WAN, DMZ, and LAN
set interfaces ethernet eth0 address '10.0.17.136/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth0 hw-id '00:50:56:a1:16:ab'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'DMZ'
set interfaces ethernet eth1 hw-id '00:50:56:a1:92:dc'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'LAN'
set interfaces ethernet eth2 hw-id '00:50:56:a1:1f:f7'
set interfaces loopback lo

# NAT rule 10 DMZ to WAN
set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'

# NAT rule 20 LAN to WAN
set nat source rule 20 description 'NAT FROM LAN to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'

# NAT rule 30 MGMT to WAN
set nat source rule 30 description 'NAT FROM MGMT TO WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'

# Set network routes
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

# Configure dns forwarding from DMZ and LAN
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system

# configure ssh from anywhere
set service ssh listen-address '0.0.0.0'

set system config-management commit-revisions '100'
set system conntrack modules ftp
set system conntrack modules h323
set system conntrack modules nfs
set system conntrack modules pptp
set system conntrack modules sip
set system conntrack modules sqlnet
set system conntrack modules tftp
set system console device ttyS0 speed '115200'

# set system host-name
set system host-name 'fw1-derek'

set system login user vyos authentication encrypted-password '$6$YUTCBnIl7XuxPfv7$UQXsMiDLSJsDs9mPJ2PQ.9IjjMks5MrKu6IlQRJsS.VIvkYeQXFvupJVrZMTQFYjkbTkRshVAYECJS337kHAS/'
set system login user vyos authentication plaintext-password ''
set system name-server '10.0.17.2'
set system ntp server time1.vyos.net
set system ntp server time2.vyos.net
set system ntp server time3.vyos.net
set system syslog global facility all level 'info'
set system syslog global facility protocols level 'debug'

# set the zone policies for each rule
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
set zone-policy zone DMZ interface 'eth1'
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
set zone-policy zone LAN interface 'eth2'
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
set zone-policy zone WAN interface 'eth0'
```

### fw-mgmt
```
# LAN to MGMT
set firewall name LAN-to-MGMT default-action 'drop'
set firewall name LAN-to-MGMT enable-default-log

# Rule 1: allow established and related connections back from LAN to MGMT
set firewall name LAN-to-MGMT rule 1 action 'accept'
set firewall name LAN-to-MGMT rule 1 description 'allow connections back out'
set firewall name LAN-to-MGMT rule 1 state established 'enable'

# Rule 10: agent to wazuh server
set firewall name LAN-to-MGMT rule 10 action 'accept'
set firewall name LAN-to-MGMT rule 10 description 'agent to wazuh server'
set firewall name LAN-to-MGMT rule 10 destination address '172.16.200.10'
set firewall name LAN-to-MGMT rule 10 destination port '1514,1515'
set firewall name LAN-to-MGMT rule 10 protocol 'tcp'

# Rule 20: Mgmt to Wazuh ports 443 and 22
set firewall name LAN-to-MGMT rule 20 action 'accept'
set firewall name LAN-to-MGMT rule 20 description 'Mgmt to Wazuh ports 443 and 22'
set firewall name LAN-to-MGMT rule 20 destination address '172.16.200.10'
set firewall name LAN-to-MGMT rule 20 destination port '443,22'
set firewall name LAN-to-MGMT rule 20 protocol 'tcp'

# MGMT to LAN
set firewall name MGMT-to-LAN default-action 'drop'
set firewall name MGMT-to-LAN description 'MGMT to DMZ'
set firewall name MGMT-to-LAN enable-default-log

# Rule 1: allow established and related connections back from MGMT to LAN
set firewall name MGMT-to-LAN rule 1 action 'accept'
set firewall name MGMT-to-LAN rule 1 description 'allow connections back out'
set firewall name MGMT-to-LAN rule 1 state established 'enable'

# Rule 10: MGMT to LAN
set firewall name MGMT-to-LAN rule 10 action 'accept'
set firewall name MGMT-to-LAN rule 10 description 'MGMT to LAN'
set firewall name MGMT-to-LAN rule 10 destination address '172.16.150.0/24'

# Rule 20: Allow HTTP/HTTPS rom MGMT to web01
set firewall name MGMT-to-LAN rule 20 action 'accept'
set firewall name MGMT-to-LAN rule 20 description 'Allow HTTP/HTTPS rom MGMT to web01'
set firewall name MGMT-to-LAN rule 20 destination address '172.16.50.3'
set firewall name MGMT-to-LAN rule 20 destination port '80,443'
set firewall name MGMT-to-LAN rule 20 protocol 'tcp'
set firewall name MGMT-to-LAN rule 20 tcp

# Set interfaces for LAN and MGMT
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'DEREK-LAN'
set interfaces ethernet eth0 hw-id '00:50:56:a1:f0:fd'
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'DEREK-MGMT'
set interfaces ethernet eth1 hw-id '00:50:56:a1:f3:43'
set interfaces loopback lo

# set nat rules MGMT to LAN
set nat source rule 10 description 'NAT from mgmt to lan'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.200.0/28'
set nat source rule 10 translation address 'masquerade'

# set networking, RIP for mgmt
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'

# set the default gateway of all traffic as the next hop
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

# set the next hop for traffic from DMZ to default gateway
set protocols static route 172.16.50.0/29 next-hop 172.16.150.2

# configure dns
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system

# configure ssh from anywhere
set service ssh listen-address '0.0.0.0'

set system config-management commit-revisions '100'
set system conntrack modules ftp
set system conntrack modules h323
set system conntrack modules nfs
set system conntrack modules pptp
set system conntrack modules sip
set system conntrack modules sqlnet
set system conntrack modules tftp
set system console device ttyS0 speed '115200'

# set hostname
set system host-name 'fw-mgmt-derek'

set system login user vyos authentication encrypted-password '$6$YUTCBnIl7XuxPfv7$UQXsMiDLSJsDs9mPJ2PQ.9IjjMks5MrKu6IlQRJsS.VIvkYeQXFvupJVrZMTQFYjkbTkRshVAYECJS337kHAS/'
set system login user vyos authentication plaintext-password ''
set system name-server '172.16.150.2'
set system ntp server time1.vyos.net
set system ntp server time2.vyos.net
set system ntp server time3.vyos.net
set system syslog global facility all level 'info'
set system syslog global facility protocols level 'debug'

# set zone policies
set zone-policy zone LAN from MGMT firewall name 'MGMT-to-LAN'
set zone-policy zone LAN interface 'eth0'
set zone-policy zone MGMT from LAN firewall name 'LAN-to-MGMT'
set zone-policy zone MGMT interface 'eth1'
```
