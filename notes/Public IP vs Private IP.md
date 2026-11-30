# Public IP vs Private IP

## 1. Introduction

An IP (Internet Protocol) address is a logical address assigned to a device or network interface to enable communication over a network.

IP addresses are mainly classified into two categories:

1. Public IP Address
2. Private IP Address

Both are used to identify devices, but they serve different purposes in networking.

---

## 2. What is a Public IP Address?

A Public IP address is an IP address that is globally routable over the Internet.

It is used to identify a network or device when communicating with other networks over the public Internet.

### Features of Public IP

- Globally unique within the public Internet routing system.
- Routable over the Internet.
- Usually assigned by an Internet Service Provider (ISP).
- Used for communication between different networks.
- Can be assigned to routers, servers and other Internet-facing devices.

### Example

```text
8.8.8.8
1.1.1.1
```

These are examples of public IPv4 addresses.

### Uses of Public IP

- Hosting websites and web servers.
- Providing Internet connectivity.
- Remote access to network services.
- Communication between different networks.
- Hosting publicly accessible applications.

---

## 3. What is a Private IP Address?

A Private IP address is an IP address used within a local network, such as a home, school or office network.

Private IP addresses are not directly routable over the public Internet.

They allow devices within the same private network to communicate with each other.

### Features of Private IP

- Used within local networks.
- Not directly routable over the public Internet.
- Can be reused in different private networks.
- Commonly assigned by a router using DHCP.
- Usually uses NAT to access the Internet.

### Private IPv4 Address Ranges

There are three reserved private IPv4 address ranges defined by RFC 1918.

| Class | Private IP Range |
|---|---|
| Class A | 10.0.0.0 – 10.255.255.255 |
| Class B | 172.16.0.0 – 172.31.255.255 |
| Class C | 192.168.0.0 – 192.168.255.255 |

### Examples

```text
192.168.1.10
10.0.0.5
172.16.0.20
```

These are examples of private IPv4 addresses.

### Uses of Private IP

- Connecting computers within a home network.
- Communication between office devices.
- Connecting printers and network storage devices.
- Internal server communication.
- Creating private organizational networks.

---

## 4. Difference Between Public IP and Private IP

| Public IP | Private IP |
|---|---|
| Globally routable | Not directly Internet-routable |
| Used for Internet communication | Used within local networks |
| Usually assigned by an ISP | Usually assigned by a local router or network administrator |
| Must be unique within the public Internet routing system | Can be reused in different private networks |
| Can be directly reachable from the Internet if routing and firewall rules allow | Requires routing or address translation for public Internet access |
| Used by public-facing servers | Used by computers, phones and other internal devices |

---

## 5. What is NAT?

NAT stands for Network Address Translation.

NAT is a networking technique that translates IP addresses when traffic passes between networks.

It is commonly used to allow multiple devices with private IP addresses to access the Internet using a public IP address.

### How NAT Works

1. A device inside a private network sends a request to the Internet.
2. The router receives the request.
3. NAT translates the private source IP address into a public IP address.
4. The request is sent to the destination server.
5. The router uses its translation table to forward the returning traffic to the correct internal device.

### Example

```text
Private Network

Laptop: 192.168.1.10
Phone:  192.168.1.11
PC:     192.168.1.12
          |
          |
       Router
         NAT
          |
          |
    Public IP Address
      203.0.113.10
          |
          |
       Internet
```

Note: The public IP in this diagram is an example address reserved for documentation, not a real public service address.

### Types of NAT

1. Static NAT – Maps one private IP address to one public IP address.
2. Dynamic NAT – Maps private IP addresses to public IP addresses from an available pool.
3. PAT (Port Address Translation) – Allows multiple private devices to share one public IP address using different port numbers.

PAT is commonly used in home routers.

---

## 6. Public and Private IP in Cybersecurity

Understanding public and private IP addresses is important in cybersecurity.

### 1. Network Scanning

Security professionals use tools like Nmap to discover devices and open ports within authorized networks.

### 2. Firewall Configuration

Firewalls use IP addresses and network ranges to control incoming and outgoing traffic.

### 3. IP Address Investigation

Security analysts examine public IP addresses to investigate suspicious network connections.

### 4. Network Segmentation

Private IP ranges help organizations divide their internal networks into separate sections.

### 5. Attack Surface Management

Public-facing IP addresses and services need to be monitored because they may be accessible to external attackers.

---

## 7. Practical Commands

### 1. Find Your Private IP Address (Windows)

```cmd
ipconfig
```

Look for the IPv4 Address under your active network adapter.

### 2. Find Your Public IP Address

```cmd
nslookup myip.opendns.com resolver1.opendns.com
```

This can return your public IPv4 address using OpenDNS.

### 3. Display Network Configuration

```cmd
ipconfig /all
```

Displays detailed information about network adapters, IP addresses, subnet masks and default gateways.

### 4. View Active Network Connections

```cmd
netstat -ano
```

Displays active connections, listening ports and process IDs.

---

## 8. Important Points to Remember

- Public IP addresses are globally routable over the Internet.
- Private IP addresses are used within local networks.
- Private IPv4 addresses are defined by RFC 1918.
- Private IP addresses can be reused in different networks.
- NAT allows private network devices to communicate with the Internet.
- PAT allows multiple devices to share one public IPv4 address.
- A public IP address does not automatically mean a device is accessible from the Internet; firewall and routing rules also matter.

---

## 9. Summary

Public IP addresses are used for communication over the Internet, while private IP addresses are used within local networks.

Private IP addresses commonly use NAT to access the Internet through a public IP address.

Understanding public and private IP addressing is essential for networking, subnetting, firewall configuration and cybersecurity.
