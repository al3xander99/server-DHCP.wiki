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