#Welcome to the Internet-connection-sharing wiki!

Here I want to show you how you can connect a PC or a laptop computer (or more) to the internet while it has a private static IP address.
-------------------- 
### Requirements: 
two PCs - one of them should have two Network Interface Cards. 

OS UBUNTU

Ethernet cables.

Ethernet Switch.
 
---------------------
### Topology:
A PC with Internet connection is connected to a laptop via Ethernet switch. PC is a gateway for the laptop to let it connect to the Internet 
(http://postimg.org/image/baakja0v5/)

--------------
## Step One : Configuring PC 

As mentioned before we have two interfaces called eth1 and eth2.
 
WAN = eth1 with public IP xx.xx.xx.xx e.g. 100.82.31.75 netmask 255.255.255.224

LAN = eth2 with private IP yy.yy.yy.yy e.g. 192.168.3.2 netmask 255.255.255.0
 
Please note that these IP addresses are set as below:  

 To set the IP address for WAN we need to run: 

    $ sudo ifconfig eth1 down

    $ sudo dhclient eth1 

So the PC will get a public IP address for eth1 from DHCP server. 

However, to set a static IP address for eth2 we have to follow these steps: 

    $ sudo ifconfig eth2 down

    $ sudo ifconfig eth2 192.168.3.2 netmask 255.255.255.0 up

### another way:

We also can set these configuration using:

    $ sudo vim /etc/network/interfaces
---------------------------------

    auto eth2 

    iface eth2 inet static

    iface 192.168.3.2

    netmask 255.255.255.0

Then write these information in the file, save and exit.
(To save and exit from vim, first press "ESC" button, then type ":wq!".)
     
Now you need to restart the network. 

--------------
## Step Two: Configuring laptop 

we need to set a static IP address in laptop as well so the available interface in laptop is eth0:
 
    $ sudo ifconfig eth0 down

    $ sudo ifconfig eth0 192.168.3.12 netmask 255.255.255.0 up

This IP address should be in the same network as eth2 in PC. 

-------------------------
## Step Three: Make a route between PC and laptop ##

After that we need to make a route between these to interfaces. So we need to add interfaces and gateway as below: 

    $ route add -net 192.168.3.0 netmask 255.255.255.0 dev eth0

    $ route add default gw 192.168.3.2

Now we can ping PC using 192.168.3.2 from laptop. But there is no connection to the Internet from laptop. To do that we should follow next step. 

--------------------------
## Step Four: Enabling IP Forwarding and NAT

We use the information from this website, which helped us to enable them. 

https://www.howtoforge.com/nat_iptables

After following these steps the laptop can ping 8.8.8.8 which is the IP address of the google. But when we tried to connect to the Internet via web browser, it didn't work. 

----------------------------
## Step Five: Internet Connection via Web Browser 

So connect to the Internet via web browser using the dns name server of the websites, we needed to set the dns name server manually for the laptop network interface(eth0) as below: 

    $ vim /etc/network/interfaces

    auto eth0 

    iface eth0 inet static

    iface 192.168.3.12

    netmask 255.255.255.0

    gateway 192.168.3.2

    dns-nameservers 130.102.2.15

    dns-nameservers 8.8.8.8

Note: every time you set the IP address you need to restart the network using: 

    sudo service network-manager restart

Now enjoy your connection to the internet! :)


