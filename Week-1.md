## Deliverables

**Deliverable 1**
![{3746DCD8-03EF-4DB6-9DCA-65043A22CD66}](https://github.com/user-attachments/assets/4f7fe996-c0b3-4803-ba70-d1d6c61df916)

**Deliverable 2**
![{67C20F87-82EF-4BDA-AAA0-52DB0923EF2C}](https://github.com/user-attachments/assets/d3084e6f-9401-4fd2-b9a6-95aa9e7f86fe)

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