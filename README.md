# halo1

```bash

enable
configure terminal
hostname SW1
enable password cisco
enable secret ErősJelszó123
line console 0
password console123
login
ex
banner motd #Illetéktelen hozzáférés tilos!#
service password-encryption
show running-config
copy running-config startup-config
write


configure terminal
interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
ex
ip default-gateway 192.168.1.1

configure terminal
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0

ssh
hostname SW1
ip domain-name than.local
username admin secret Jelszo123
crypto key generate rsa
1024
ip ssh version 2
line vty 0 4
login local
transport input ssh




```
