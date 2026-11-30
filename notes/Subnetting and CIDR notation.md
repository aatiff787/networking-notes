# Subnetting and CIDR Notation

## 1. What is Subnetting?

Subnetting is the process of dividing a large network into smaller networks called subnets.

It helps network administrators manage IP addresses efficiently, improve network organization and reduce unnecessary network traffic.

### Why is Subnetting Important?

- Divides large networks into smaller networks.
- Improves network management.
- Helps organize devices into separate networks.
- Makes IP address allocation more efficient.
- Helps improve network security through network segmentation.
- Reduces unnecessary broadcast traffic.

### Example

Suppose an organization has 200 computers.

Instead of keeping all computers in one large network, the organization can divide them into smaller subnets for different departments.

For example:
- HR Department
- IT Department
- Finance Department
- Management Department

Each department can have its own subnet.

---

## 2. What is a Subnet Mask?

A subnet mask is a 32-bit number used with an IPv4 address to identify the network portion and host portion of an IP address.

It determines which part of an IP address identifies the network and which part identifies individual devices.

### Example

```text
IP Address:  192.168.1.10
Subnet Mask: 255.255.255.0
```

In this example:

- Network portion: 192.168.1
- Host portion: 10

The subnet mask tells us that the first 24 bits represent the network portion.

---

## 3. What is CIDR Notation?

CIDR stands for Classless Inter-Domain Routing.

CIDR notation is a method of representing an IP address along with its network prefix length.

It uses a slash followed by a number to indicate how many bits belong to the network portion.

### Example

```text
192.168.1.10/24
```

Here:

- `192.168.1.10` = IP address.
- `/24` = 24 network bits.
- Remaining 8 bits = Host bits.

Since IPv4 contains 32 bits:

32 - 24 = 8 host bits.

CIDR allows flexible allocation of IP addresses without relying on traditional Class A, B and C boundaries.

---

## 4. Common CIDR Notations and Subnet Masks

| CIDR | Subnet Mask | Total Addresses |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /29 | 255.255.255.248 | 8 |
| /30 | 255.255.255.252 | 4 |

Note: These are total addresses in each subnet, not necessarily usable host addresses. For ordinary IPv4 subnets, the network and broadcast addresses are reserved.

---

## 5. Important Terms in Subnetting

### 1. Network Address

The first address in a subnet.

It identifies the network itself and cannot normally be assigned to an individual host.

### 2. Broadcast Address

The last address in a traditional IPv4 subnet.

It is used to send packets to all hosts on that subnet.

### 3. Usable Host Addresses

The IP addresses available for assigning to devices within a subnet.

### 4. Host Bits

The bits remaining after the network prefix.

They are used to identify individual hosts within a subnet.

### 5. Network Bits

The bits identified by the CIDR prefix.

They represent the network portion of an IP address.

---

## 6. Important Subnetting Formulas

These formulas are useful for calculating subnet sizes.

### Total Number of IP Addresses

```text
Total Addresses = 2^h
```

Where:
- h = Number of host bits.

### Usable Host Addresses

For ordinary IPv4 subnets:

```text
Usable Hosts = 2^h - 2
```

The two reserved addresses are:
- Network Address
- Broadcast Address

Note: Special cases such as /31 point-to-point networks and /32 host routes follow different rules.

### Number of Host Bits

```text
Host Bits = 32 - CIDR Prefix
```

### Example

For a /24 network:

Host Bits = 32 - 24 = 8

Total Addresses = 2^8 = 256

Usable Hosts = 256 - 2 = 254

---

## 7. Practical Subnetting Example

Consider the following network:

```text
192.168.1.0/24
```

### Step 1: Identify the CIDR Prefix

CIDR = /24

### Step 2: Calculate Host Bits

32 - 24 = 8

### Step 3: Calculate Total Addresses

2^8 = 256

### Step 4: Calculate Usable Hosts

256 - 2 = 254

### Step 5: Identify the Network and Broadcast Addresses

Network Address:

```text
192.168.1.0
```

First Usable IP:

```text
192.168.1.1
```

Last Usable IP:

```text
192.168.1.254
```

Broadcast Address:

```text
192.168.1.255
```

Therefore, the network supports 254 usable host addresses.

---

## 8. Subnetting Example: Dividing a Network

Suppose we have:

```text
192.168.1.0/24
```

We want to divide it into four equal subnets.

### Step 1: Calculate the New Prefix

A /24 network has 256 total addresses.

To create four equal subnets, we need 2 additional network bits because:

2^2 = 4 subnets.

New prefix:

```text
/24 + 2 = /26
```

### Step 2: Calculate Addresses Per Subnet

Host bits = 32 - 26 = 6

Total addresses = 2^6 = 64

Usable hosts = 64 - 2 = 62

### Step 3: Identify the Four Subnets

| Subnet | Network Address | Usable IP Range | Broadcast |
|---|---|---|---|
| 1 | 192.168.1.0 | .1 – .62 | .63 |
| 2 | 192.168.1.64 | .65 – .126 | .127 |
| 3 | 192.168.1.128 | .129 – .190 | .191 |
| 4 | 192.168.1.192 | .193 – .254 | .255 |

Each subnet contains:
- 64 total addresses.
- 62 usable host addresses.

---

## 9. Importance of Subnetting in Cybersecurity

Subnetting is important for securing and managing computer networks.

### 1. Network Segmentation

Organizations divide networks into smaller sections to separate departments, servers and sensitive systems.

### 2. Firewall Rules

Firewalls can use subnet ranges to control which networks are allowed to communicate.

### 3. Network Scanning

Security professionals use subnet ranges to identify devices and discover open ports within authorized networks.

### 4. Limiting Network Exposure

Separating sensitive systems into different subnets can reduce unnecessary access between devices.

### 5. Network Monitoring

Security teams monitor traffic between different subnets to identify suspicious activity.

---

## 10. Practical Commands

### 1. Find Your IP Address and Subnet Mask

```cmd
ipconfig
```

Displays your IPv4 address, subnet mask and default gateway.

### 2. Display Detailed Network Information

```cmd
ipconfig /all
```

Displays detailed information about network adapters.

### 3. Scan a Subnet Using Nmap

```bash
nmap -sn 192.168.1.0/24
```

Performs host discovery across the specified IPv4 subnet.

### 4. Scan Specific Ports Across a Subnet

```bash
nmap -p 80,443 192.168.1.0/24
```

Checks the specified TCP ports across the subnet.

Only scan networks and devices you own or have permission to test.

---

## 11. Summary

Subnetting is the process of dividing a large network into smaller networks called subnets.

CIDR notation represents the network prefix length of an IP address.

Subnetting helps improve network organization, IP address allocation, network performance and security.

Understanding subnetting is essential for network administration, penetration testing, Nmap scanning and cybersecurity.
