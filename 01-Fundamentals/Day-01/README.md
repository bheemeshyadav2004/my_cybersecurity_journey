# Day 01 – Networking Fundamentals 🌐

## 🎯 Learning Objectives

Understand how computers communicate with each other over a network and how devices access the internet.

## 1. Introduction to Networking

A computer network is a group of connected devices that communicate and share information.

Examples:
- Computers connected in a college lab.
- Smartphones connected to the same Wi-Fi.
- Servers communicating with websites.

## 2. Types of Networks

| Network | Full Form | Purpose |
|---|---|---|
| LAN | Local Area Network | Connects devices within a small area |
| MAN | Metropolitan Area Network | Connects networks across a city |
| WAN | Wide Area Network | Connects networks across large geographical areas |

## 3. Client-Server Architecture

- Client: A device or application that requests a service.
- Server: A computer or application that provides the requested service.

Example: When I open a website, my browser acts as the client and the website's server responds to my request.

## 4. IP Addresses

An IP address identifies a device's network interface so that it can communicate over an IP network.

### IPv4
- Uses 32 bits.
- Example: `192.168.1.10`

### IPv6
- Uses 128 bits.
- Developed to provide a much larger address space.

## 5. Public IP vs Private IP

### Private IP
- Used inside local networks.
- Usually assigned by a router.
- Not directly reachable from the public internet.

Examples:
- `192.168.1.10`
- `10.0.0.5`

### Public IP
- Used to identify a network's internet-facing connection.
- Assigned by an internet service provider or upstream network.

### Practical Example: PG Wi-Fi

Imagine 10 people in a PG sharing one Jio Wi-Fi connection.

- Each person's device can have its own private IP address.
- The router connects the PG network to the internet.
- Devices generally share the same public IP when accessing the internet through that connection, using NAT.

## 6. MAC Address

A MAC address is a link-layer address associated with a network interface.

Example:

`A4:5E:60:12:AB:CD`

It helps identify network interfaces within a local network.

## 7. Network Protocols

A network protocol is a set of rules that allows devices to communicate.

Examples:

| Protocol | Purpose |
|---|---|
| HTTP | Transfers web content |
| HTTPS | Secure communication with websites |
| TCP | Reliable, connection-oriented communication |
| UDP | Connectionless communication |
| DNS | Converts domain names into IP addresses |
| DHCP | Automatically provides network configuration |
| FTP | Transfers files |

## 8. DHCP

DHCP stands for Dynamic Host Configuration Protocol.

It automatically provides network configuration to devices, such as:
- IP address
- Subnet mask
- Default gateway
- DNS server information

### DHCP Process – DORA

1. Discover – The client searches for a DHCP server.
2. Offer – The server offers an IP address.
3. Request – The client requests the offered address.
4. Acknowledge – The server confirms the assignment.

## 9. Default Gateway

A default gateway is the device that forwards traffic from a local network to other networks when no more specific route is available.

Example: In a typical home or PG network, the Wi-Fi router acts as the default gateway.

## ✅ Day 01 Summary

Topics studied:

- Introduction to computer networking
- LAN, MAN and WAN
- Client-server architecture
- IPv4 and IPv6
- Public and private IP addresses
- MAC addresses
- Network protocols
- DHCP and its DORA process
- Default gateway
- NAT using the shared PG Wi-Fi example

**Next Learning Stage:** Day 02 – Linux Fundamentals 🐧
