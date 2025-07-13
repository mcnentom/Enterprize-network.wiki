Welcome to the Enterprize-network wiki!
# Project Overview
This covers a design of an enterprize that deals in Banking and Insurance. The project implements multi-floor network with:
* Hostname,Vty,line console and basic login passwords.
* Secure shell implementation for remote login.
* Vlan segmentation,trunking,port security and inter-vlan routing.
* OSPF dynamic routing.
* Cisco ASA firewall security.
* IP telephony.
* DHCP,DNS,NTP and FTP server configurations.
* Email and Http services
* NAT
## Objectives
1. Ensure inter-floor communications using routing.
2. Secure the  network using the ASA firewall.
3. Enable IP telephony services for voice communications.
4. Enable remote access and security of data packets using VPN.
## Tools used 
* Cisco packet tracer simulation tool.
* Windows PCs,routers,switches,IP phones and servers.
## Network Design 
The network consists of 4 floors with 3 office on each floor with:
* 1 layer 2 switch in each office.
* 3 layer 3 switch.
* 4 routers.
* 2 servers.
* 1 ASA firewall.
* IP phones,Access points and PCs.
## Topology
![Network Topology](https://github.com/mcnentom/Enterprize-network/blob/main/Enterprize%20Network.jpg)

This repo has the project file 
[Network File](https://github.com/mcnentom/Enterprize-network/blob/main/Enterprize%20network.pkt)
## IP Addressing Sheme
[Network IP Adressing pdf](https://github.com/mcnentom/Enterprize-network/blob/main/Enterprize%20Bank%20Network%20IP%20Addressing.pdf)
## Basic Settings
On the layer 2 switches:
* _hostname /flr1-switch/_
* _enable password /password/_
* _service password-encryption_
* _username /name/ password /password/_
> // are used to show variable terms
> Repeat for the other intermediary devices.
## SSH configuration
For remotely accessing the intermediary devices
* Ensure a hostname is configured.
* Ensure a username with a password is set for remote login.
SSH on the switches is configured using:
* _ip domain-name /enterprize.com/_
* _crypto key generate rsa_
* _line vty 0 4_
* _login local_
* _transport input ssh_
* _exit_
For SSH access:
On layer 2 switch configure:
* _int vlan 10_
* _ip address 192.168.10.2 255.255.255.224_
* _exit_
> On the other switch this is also confiured based on the vlans configured on them.

For layer 3 switch SSH can be done through the vlan gateway ip or through the interface connecting to routers.
To do this the switchport must be converted from a switchport to an interface using:
* _int range gig1/0/1-2_
* _no switchport_
* _exit_

Then assign an ip to the interface formed using:
* _int gig1/0/1_
* _ip address 10.10.10.1 255.255.255.252_
* _no shutdown_
* _exit_

> 10.10.10.1 is the point to point network between the core and distribution layer.

Repeat for int gig1/0/2 changing the ip address.
For SSH access on the router the interface are assigned an IP as:
* _int fa0/1_
* _ip address 10.10.10.2 255.255.255.252_
* _no shutdwon_
* _exit_

Repeat for the other interfaces with the network id of the network between the interfaces.

## VLAN and inter-VLAN Routing
### VLANS
Configure on the layer 2 switch Using:
* _Vlan 10_
* _name mgt_
* _exit_
* _int range fa0/3-6_
* _switchport mode access_
* _switchport access vlan 10_
* _exit_
> Repeated for the other vlan with variable being the vlan_id,name,interface accessing the vlan.

Upon completion write the changes using:
* _do wr_

### inter-VLAN routing
Configured on the layer 3 switch using:
* _int vlan 10_
* _ip address 192.168.10.1 255.255.255.224_
* _no shutdown_
* _exit_
> Repeated for other vlan with variables being vlan_id and default gateway ip address.

Enable routing on the switch to allow vlan communications using:
* _ip routing_
* _exit_

Save the changes using:
* _do wr_

### Trunking
Switchport trunking is set on the layer 2 switch using:
* _int fa0/1_
* _switchport mode trunk_
* _exit_

### Port security
The access ports on the layer 2 switch had port security configured through:
* _int range fa0/3-24_
* _switchport port-security_
* _switchport port-security mac-address sticky_
* _switchport port-security violation shutdown_
* _exit_

## OSPF Dynamic routing
The router and layer 3 switches have different network ids connected to different interfaces.
To ensure other routers and layer 3 switch know the network another router has OSPF was used to advertised the networks.
To configure OSPF:
* _router ospf 10_
* _router-id 1.1.1.1_
* _network 10.10.10.0 0.0.0.3 area 0_
*/Add other network the device is connected to/*

> The same configuration is done on the other devices with router-id and the network id changing depending on the networks the device is connected to.

ASA firewall security settings.
### Interface addressing.
* _int gig0/0_
* _no shutdown_
* _ip address 20.20.20.1 255.255.255.252_
* _nameif INSIDE_
* _security-level 100_
* _exit_

> For INSIDE network the security level is set to 100 since this network is trusted. For outside network it will be set to 0.

### SSH on the firewall
SSH on the firewall was configured differently from the router and switches.
> First ensure the firewall has hostname and username with a password are configured on the firewall.

> Enable local AAA for the username for SSH.

* _aaa authentication ssh console local_
* _crypto key generate rsa modulus 1024_
* _ssh 192.168.10.0 255.255.255.224 INSIDE_
* _ssh timeout 5_

### NAT configuration
The traffic from INSIDE interface(Trusted) should have its IP translated for it to be released into the public network(Untrusted) via the OUTSIDE interface.
NAT was done using:
* _object network INSIDE-OUT_
* _subnet 192.168.10.0 255.255.255.252_
* _nat (INSIDE,OUTSIDE) dynamic interface_
* _exit_

## IP Telephony
To increase QOS and reduce congestion, two vlans were used in telephony, data and voice.
Data on vlan 130,voice on vlan 140.
To configure telephony:

On the switch:
* _vlan 130_
* _name Data_
* _exit_
* _vlan 140_
* _name voice_
* _exit_
* _int range fa0/1-4_
* _switchport mode access_
* _switchport access vlan 130_
* _exit_
* _int range fa0/4-24_
* _switchport mode access_
* _switchport voice vlan 140_
* _exit_

On the router:
> enable dhcp service for the ip phones:
* _service dhcp_
* _ip dhcp pool voice_
* _network 192.168.11.160 255.255.255.224_
* _default-router 10.10.10.14_
* _option 150 ip 10.10.10.14_
* _exit_

Configure the service:
* _telephony-service_
* _max-dn 20_
* _max-ephones 20_ 
* _ip source-address 10.10.10.14 port 2000_
* _auto assign 1 to 20_

Configure the number scheme:
* _ephone-dn 1_
* _number 101_
* _exit_

> Repeat with variables being the ephone directory id and number

## DHCP,DNS,NTP and FTP Config
The server is set to have a static ip addressing to avoid it changing as other devices in the network will be constantly communicating with it.

For DHCP:
1. on the server >services >DHCP.
2. Each vlan is configured with default gateway,name,starting ip,address of the DNS server and number of users.

> The server address should be added to vlan configuration on the layer 2 switch when configuring vlan or inter-vlan routing on the multi-layer switch:

* _ip helper-address 192.168.11.100_

For DNS:
1. On the server > service > DNS
2. Turn on the service > give a name of the address > address to resolve to when the name is typed > Add.

For NTP:
1. On the server > service > NTP> ON
2. On the intermediary devices CLI:
* _ntp server 192.168.11.100(ip address of server)_
> the devices now syncs with the NTP server and gets its time from the server.

For FTP
1. On the server > services > FTP > ON
2. Set a username and password.
3. Set the priviledge the user created will have by checking the checkboxes.
4. On the end devices CLI such as the PC:
* _ftp 192.168.11.100(address of ftp server)_
* _Enter the username and password_

> The Pc now has access to the ftp server and one can put or get files stored here.

## Email and HTTP config
For Email:
1. On the server > services > Email
2. Set the domain name such as enterprize.com,gmail.com
3. Create users and a password.
4. On one PC > desktop > email then configure a user with one of the email. Set up a second email on another PC.
> The email can be tested by sending an email to the user on the other PC.

For HTTP:
1. On the server > HTTP
1. The index.html file can be edited then saved.
1. On the PC > desktop > web Browser.
1. Enter the URL as in the DNS server and when you click go or enter the info in the index.html file should be rendered.
 

## NAT
* _int gig1/1_
* _ip add 20.20.20.1 255.255.255.252_
* _nameif INSIDE_
* _security-level 100_
* _exit_
* _int gig1/2_
* _ip add 30.30.30.1 255.255.255.252_
* _nameif OUTSIDE_
* _security-level 0_
* _exit_
* _router ospf 20_
* _router-id 9.9.9.9_
* _network 30.30.30.0 255.255.255.252 area 0_
* _network 20.20.20.0 255.255.255.252 area 0_
* _exit_
* _route OUTSIDE 0.0.0.0 0.0.0.0 30.30.30.2_
* _object network INSIDE-OUT_
* _subnet 20.20.20.0 255.255.255.252_
* _nat (INSIDE,OUTSIDE) dynamic interface_
* _exit_
* _wr mem_



