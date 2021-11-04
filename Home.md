# Welcome to the DHCP Server's wiki! ^ _ ^

! DHCP stands for Dynamic Host Configuration Protocol !

* A DHCP Server is a network server that automatically provides and assigns IP addresses, default gateways and other network parameters to client devices. It relies on the standard protocol known as Dynamic Host Configuration Protocol or DHCP to respond to broadcast queries by clients.

<p align="center">
  <img width="500" height="270" src="https://cybersecuritynews.co.uk/wp-content/uploads/2015/01/how-does-DHCP-work.png">
</p>


* The technology eliminates the need for individually configuring network devices manually, and consists of two network components, a centrally installed network DHCP server and client instances of the protocol stack on each computer or device. When connected to the network, and periodically thereafter, a client requests a set of parameters from the DHCP server using the DHCP protocol.

* DHCP can be implemented on networks ranging in size from residential networks to large campus networks and regional ISP networks. Many routers and residential gateways have DHCP server capability. Most residential network routers receive a unique IP address within the ISP network. Within a local network, a DHCP server assigns a local IP address to each device.

* DHCP services exist for networks running Internet Protocol version 4 (IPv4), as well as version 6 (IPv6). The IPv6 version of the DHCP protocol is commonly called DHCPv6.

## Components of DHCP

1. **DHCP Server** - It is typically a server or a router that holds the network configuration information.

2. **DHCP Client** - It is the endpoint that gets the configuration information from the server like any computer or mobile.

3. **DHCP Relay Agent** - If you have only one DHCP Server for multiple LAN’s then the DHCP relay agent present in every network will forward the DHCP request to the servers. This because the DHCP packets cannot travel across the router. Hence, the relay agent is required so that DHCP servers can handle the request from all the networks.

4. **IP address pool** - It contains the list of IP address which are available for assignment to the client.

5. **Subnet Mask** - It tells the host that in which network it is currently present.

6. **Lease Time** - It is the amount of time for which the IP address is available to the client. After this time the client must renew the IP address.

7. **Gateway Address** - The gateway address lets the host know where the gateway is to connect to the internet.

## Operations

* The DHCP employs a connectionless service model, using the User Datagram Protocol (UDP). It is implemented with two UDP port numbers for its operations which are the same as for the bootstrap protocol (BOOTP). UDP port number 67 is the destination port of a server, and UDP port number 68 is used by the client.

* DHCP operations fall into four phases: server discovery, IP lease offer, IP lease request, and IP lease acknowledgement. These stages are often abbreviated as DORA for [D]iscovery, [O]ffer, [R]equest, and [A]cknowledgement.

* The DHCP operation begins with clients broadcasting a request. If the client and server are on different subnets, a DHCP Helper or DHCP Relay Agent may be used. Clients requesting renewal of an existing lease may communicate directly via UDP unicast, since the client already has an established IP address at that point. Additionally, there is a BROADCAST flag (1 bit in 2 byte flags field, where all other bits are reserved and so are set to 0) the client can use to indicate in which way (broadcast or unicast) it can receive the DHCPOFFER: 0x8000 for broadcast, 0x0000 for unicast. Usually, the DHCPOFFER is sent through unicast. For those hosts which cannot accept unicast packets before IP addresses are configured, this flag can be used to work around this issue.

<p align="center">
  <img width="500" height="270" src="https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.computernetworkingnotes.com%2Fccna-study-guide%2Fhow-dhcp-works-explained-with-examples.html&psig=AOvVaw3Y8JZ0NTxtGpzTOWXJRMlY&ust=1636145485963000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCIjGmYbL__MCFQAAAAAdAAAAABA6">
</p>

