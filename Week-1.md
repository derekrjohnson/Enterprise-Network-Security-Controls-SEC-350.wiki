## Deliverables

**Deliverable 1**
![{3746DCD8-03EF-4DB6-9DCA-65043A22CD66}](https://github.com/user-attachments/assets/4f7fe996-c0b3-4803-ba70-d1d6c61df916)

**Deliverable 2**
![{67C20F87-82EF-4BDA-AAA0-52DB0923EF2C}](https://github.com/user-attachments/assets/d3084e6f-9401-4fd2-b9a6-95aa9e7f86fe)

**Deliverable 3**
![{9C4F41AD-2004-4B48-B0DB-0C50640C8A02}](https://github.com/user-attachments/assets/b94cba78-46c2-44d8-9227-dab564332a6a)

**Deliverable 4**
![{2C794849-8FA9-410C-9A59-039386274292}](https://github.com/user-attachments/assets/76f347a6-40bd-4386-99ec-096e10ea36f1)

**Deliverable 5**
![{177B5F13-5286-469D-BCDF-6D3DE0CF1712}](https://github.com/user-attachments/assets/a75deb59-a8e4-4eb0-9a60-49e030643c11)

**Deliverable 6**
![{6C655E71-AD15-41B0-8A9C-780D49B03657}](https://github.com/user-attachments/assets/ff59fa9e-079f-45c7-825c-01009cedde80)

**Deliverable 7**
![{0B13B850-A6BC-4E24-9FA8-03D3BBBBDBFD}](https://github.com/user-attachments/assets/0e665db0-5146-4888-863a-a29ccda03ddd)

**Deliverable 8**
![{7C345D65-83FF-4D4D-A7BB-2BFED0FF4D45}](https://github.com/user-attachments/assets/550b3829-ab48-4dd4-bc00-ba1b882b846f)

## Vyos commands
Enter config mode
```
configure 
```
Set Hostname
```
set system host-name fw1-derek
```
Commit and save
```
commit
save
```
Set interface description
```
set interfaces ethernet eth0 description SEC350-WAN
```
Setting network interfaces 
```
set interfaces ethernet ethX address IPADDRESS/MASK
```
Set a static route
```
set protocols static route <from> next-hop <next hop>
```
Set name server
```
set system name-server <dns server>
```
NAT and DNS forwarding
```
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade

set service dns forwarding listen-address <address>
set service dns forwarding allow-from <network>
set service dns forwarding system
```
### Syslog
Configure udp and tcp over port 514
<p>
![{B7B16C96-0AB0-478D-9703-91061961B4E0}](https://github.com/user-attachments/assets/6b27e96f-5521-4ee3-9713-28346d4ae81f)
</p>

Using netstat to see what ports are listening
```
netstat -tupan | grep 514 
```
Sending log message
```
logger -t test
```
Log messages
```
sudo tail /var/log/messages
```