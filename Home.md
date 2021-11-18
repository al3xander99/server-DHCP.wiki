# ![](https://media.discordapp.net/attachments/663015436148932648/894701390847422544/rock.gif) Welcome to the DHCP Server's wiki! ![](https://media.discordapp.net/attachments/663015436148932648/894701390847422544/rock.gif)

:construction: DHCP stands for **D**ynamic **H**ost **C**onfiguration **P**rotocol :construction:	

* A DHCP Server is a network server that automatically provides and assigns IP addresses, default gateways and other network parameters to client devices. It relies on the standard protocol known as Dynamic Host Configuration Protocol or DHCP to respond to broadcast queries by clients.

<p align="center">
    📷
</p>
 <p align="center">
  <img width="500" height="270" src="https://cybersecuritynews.co.uk/wp-content/uploads/2015/01/how-does-DHCP-work.png">
</p>


* The technology eliminates the need for individually configuring network devices manually, and consists of two network components, a centrally installed network DHCP server and client instances of the protocol stack on each computer or device. When connected to the network, and periodically thereafter, a client requests a set of parameters from the DHCP server using the DHCP protocol.

* DHCP can be implemented on networks ranging in size from residential networks to large campus networks and regional ISP networks. Many routers and residential gateways have DHCP server capability. Most residential network routers receive a unique IP address within the ISP network. Within a local network, a DHCP server assigns a local IP address to each device.

* DHCP services exist for networks running Internet Protocol version 4 (IPv4), as well as version 6 (IPv6). The IPv6 version of the DHCP protocol is commonly called DHCPv6.

## 🤠 Components of DHCP 🤠

1. **DHCP Server** - It is typically a server or a router that holds the network configuration information.

2. **DHCP Client** - It is the endpoint that gets the configuration information from the server like any computer or mobile.

3. **DHCP Relay Agent** - If you have only one DHCP Server for multiple LAN’s then the DHCP relay agent present in every network will forward the DHCP request to the servers. This because the DHCP packets cannot travel across the router. Hence, the relay agent is required so that DHCP servers can handle the request from all the networks.

4. **IP address pool** - It contains the list of IP address which are available for assignment to the client.

5. **Subnet Mask** - It tells the host that in which network it is currently present.

6. **Lease Time** - It is the amount of time for which the IP address is available to the client. After this time the client must renew the IP address.

7. **Gateway Address** - The gateway address lets the host know where the gateway is to connect to the internet.

## 🧾 Operations 🧾

* The DHCP employs a connectionless service model, using the User Datagram Protocol (UDP). It is implemented with two UDP port numbers for its operations which are the same as for the bootstrap protocol (BOOTP). UDP port number 67 is the destination port of a server, and UDP port number 68 is used by the client.

* DHCP operations fall into four phases: server discovery, IP lease offer, IP lease request, and IP lease acknowledgement. These stages are often abbreviated as DORA for **D**iscovery, **O**ffer, **R**equest, and **A**cknowledgement.

* The DHCP operation begins with clients broadcasting a request. If the client and server are on different subnets, a DHCP Helper or DHCP Relay Agent may be used. Clients requesting renewal of an existing lease may communicate directly via UDP unicast, since the client already has an established IP address at that point. Additionally, there is a BROADCAST flag (1 bit in 2 byte flags field, where all other bits are reserved and so are set to 0) the client can use to indicate in which way (broadcast or unicast) it can receive the DHCPOFFER: 0x8000 for broadcast, 0x0000 for unicast. Usually, the DHCPOFFER is sent through unicast. For those hosts which cannot accept unicast packets before IP addresses are configured, this flag can be used to work around this issue.

<p align="center">
    📷
</p>
<p align="center">
  <img width="500" height="270" src="https://www.computernetworkingnotes.org/images/cisco/ccna-study-guide/csg68-01-how-dhcp-works.png">
</p>

### 1. 🔍 **Discovery** 🔍

The DHCP client broadcasts a DHCPDISCOVER message on the network subnet using the destination address 255.255.255.255 (limited broadcast) or the specific subnet broadcast address (directed broadcast). A DHCP client may also request its last known IP address. If the client remains connected to the same network, the server may grant the request. Otherwise, it depends whether the server is set up as authoritative or not. An authoritative server denies the request, causing the client to issue a new request. A non-authoritative server simply ignores the request, leading to an implementation-dependent timeout for the client to expire the request and ask for a new IP address.

### 2. 💲 **Offer** 💲 

When a DHCP server receives a DHCPDISCOVER message from a client, which is an IP address lease request, the DHCP server reserves an IP address for the client and makes a lease offer by sending a DHCPOFFER message to the client. This message contains the client's client id (traditionally a MAC address), the IP address that the server is offering, the subnet mask, the lease duration, and the IP address of the DHCP server making the offer. The DHCP server may also take notice of the hardware-level MAC address in the underlying transport layer: according to current RFCs the transport layer MAC address may be used if no client ID is provided in the DHCP packet.

### 3. 🤲 **Request** 🤲

In response to the DHCP offer, the client replies with a DHCPREQUEST message, broadcast to the server, requesting the offered address. A client can receive DHCP offers from multiple servers, but it will accept only one DHCP offer. The client will produce a gratuitous ARP in order to find if there is any other host present in the network with same IP address. If there is no reply by other host, then there is no host with same IP configuration in the network and the message is broadcast to server showing the acceptance of IP address. The client must send the server identification option in the request message indicating the server whose offer the client has selected. When other DHCP servers receive this message, they withdraw any offers that they have made to the client and return the offered IP address to the pool of available addresses.

### 4. 🤝 **Acknowledgement** 🤝

When the DHCP server receives the DHCPREQUEST message from the client, the configuration process enters its final phase. The acknowledgement phase involves sending a DHCPACK packet to the client. This packet includes the lease duration and any other configuration information that the client might have requested. At this point, the IP configuration process is completed.
The protocol expects the DHCP client to configure its network interface with the negotiated parameters.
After the client obtains an IP address, it should probe the newly received address (e.g. with ARP Address Resolution Protocol) to prevent address conflicts caused by overlapping address pools of DHCP servers. If this probe finds another computer using that address, the computer should send DHCPDECLINE, broadcast, to the server.

## 🥳 Options 🥳 ##

Supplying DHCP options is a smart way to configure network clients during the early phase of network access deployment. In addition to providing the IP address, the DHCP protocol is able to set a large bunch of options that are very useful for device configuration.

Each option has a name and a numerical identifier to be transported in the protocol frames. DHCP server configuration can handle providing options to all devices asking for an IP address and also bound to a specific client identifier or mac address family.

Any client entering the network can ask for specific DHCP options in addition to its IP address (eg vendor class, hostname or authentication credentials). The list of options requested is generally used to fingerprint the DHCP clients on the network. Finally, DHCP options can be inserted by a relay agent that is forwarding a broadcasted request from the local network to a central DHCP server.

Here is the list of the most common DHCP options exchanged with clients:

* DHCP option 1: subnet mask to be applied on the interface asking for an IP address
* DHCP option 3: default router or last resort gateway for this interface
* DHCP option 6: which DNS (Domain Name Server) to include in the IP configuration for name resolution
* DHCP option 51: lease time for this IP address

Below is the list of other interesting options that can be provided to clients to ease their initial configuration:

* DHCP option 2: time offset in seconds from UTC to be applied on the current time (note: deprecated by RFC4833 – options 100 and 101)
* DHCP option 4: list of time server as stated in the RFC868 (Time Protocol)
* DHCP option 12: host name of the client, very useful for IoT and any device without user
* DHCP option 15: specifies the domain name that client should use as suffix when resolving hostnames via the Domain Name System
* DHCP option 42: list of the NTP Servers by order of preference, used for time synchronization of the client
* DHCP option 58 and 59: Renewal Time Value (T1) and Rebinding Time Value (T2)
* DHCP options 69 and 70: respectively for SMTP and POP3 servers for sending and receiving email. We do see these options often on printers and scanners
* DHCP option 81: Client Fully Qualified Domain Name – this option allows to perform automatic update of the DNS records associated to the client, mainly the A and PTR. In the option we can specify whether the client or the server will update the records and the FQDN associated to the client
* DHCP option 100: time zone POSIX string as in IEEE 1003.1
* DHCP option 101: time zone as a string like in the TZ database (eg: Europe/Paris)
* DHCP option 119: DNS domain search list that will be used to perform DNS requests based on short name using the suffixes provided in this list
* DHCP option 121: classless static route table composed of multiple network and subnet mask, this option replaces the original one numbered 33


