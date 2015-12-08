Welcome to the Internet-connection-sharing wiki!

Here I want to show you how you can connect a PC or a laptop computer to the internet while it has a private static IP address.
-------------------- 
OUR Requirements: 
two PCs - one of them should have two Network Interface Cards.
Ethernet cables.
Ethernet Switch. 
---------------------
OUR Topology: 
PC which is connected to the Internet is connected to a laptop via Ethernet switch.
![](https://www.dropbox.com/s/7qrmix79mx2tzt9/Internet%20Sharing.jpg?dl=0)

--------------
Step One : Configuring PC: 

A mentioned before we have two interfaces called eth1 and eth2. 
WAN = eth1 with public IP xx.xx.xx.xx e.g. 10.82.31.75 netmask 255.255.255.224
LAN = eth2 with private IP yy.yy.yy.yy e.g. 192.168.3.2 netmask 255.255.255.0 
(Please note that these IP addresses set as below:  
  To set the IP address for WAN we need to run 
  $ sudo ifconfig eth1 down
  $ sudo dhclient eth1 
So the DHCP server allocate a public IP address to eth1. 
However, to set an IP address for eth2 we have to follow these steps: 
  $ sudo ifconfig eth2 down
  $ sudo ifconfig eth2 192.168.3.2 netmask 255.255.255.0 up
We also can set these configuration using:
  $ sudo vim /etc/network/interfaces
   and then write these information in a file)

--------------
Step Two: Configuring laptop

we need to set a static IP address in laptop as well so the available interface in laptop is eth0: 
  $ sudo ifconfig eth0 down
  $ sudo ifconfig eth0 192.168.3.12 netmask 255.255.255.0 up
This IP address should be in the same network as eth2 in PC. 

-------------------------
Step Three: Make a route between PC and laptop

After that we need to make a route between these to interfaces. So we need to add interfaces and gateway as below: 
  $ route add -net 192.168.3.0 netmask 255.255.255.0 dev eth0
  $ route add default gw 192.168.3.2
