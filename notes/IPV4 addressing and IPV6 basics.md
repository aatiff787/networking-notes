# IPv4 Addressing and IPv6 Basics

## 1. Introduction

IP stands for Internet Protocol.

An IP address is a unique logical address assigned to a device on a network. It helps identify devices and allows data to travel between different networks.

There are two main versions of IP:

- **IPv4 (Internet Protocol Version 4)**
- **IPv6 (Internet Protocol Version 6)**

Both are used to identify devices and enable communication over networks.

---

## 2. What is IPv4?

IPv4 stands for Internet Protocol Version 4.

It is the most widely used traditional IP addressing system. IPv4 uses a 32-bit address divided into four sections called octets.

Each octet contains 8 bits and is represented using decimal numbers ranging from 0 to 255.

### Example of IPv4 Address

```text
192.168.1.10
```

An IPv4 address contains four octets:

| Octet | Value |
|---|---|
| First | 192 |
| Second | 168 |
| Third | 1 |
| Fourth | 10 |

Each octet contains 8 bits.

Therefore:

8 + 8 + 8 + 8 = 32 bits.

### IPv4 Address Structure

An IPv4 address consists of two main parts:

1. **Network ID:** Identifies the network.
2. **Host ID:** Identifies a device within that network.

The subnet mask determines which bits belong to the network and which belong to the host.

Example:

```text
IP Address:  192.168.1.10
Subnet Mask: 255.255.255.0
```

In this example:
- Network portion: 192.168.1
- Host portion: 10

---

## 3. Types of IPv4 Addresses

IPv4 addresses can be classified into different categories.

### A. Public IP Address

A public IP address is used to identify a network or device on the public Internet.

- Globally routable.
- Assigned by an Internet Service Provider or through an allocated address block.
- Used for communication over the Internet.

### B. Private IP Address

Private IP addresses are used inside local networks such as homes, schools and offices.

They are not directly routable over the public Internet.

There are three main private IPv4 ranges:

| Class | Private IP Range |
|---|---|
| Class A | 10.0.0.0 – 10.255.255.255 |
| Class B | 172.16.0.0 – 172.31.255.255 |
| Class C | 192.168.0.0 – 192.168.255.255 |

Private IP addresses commonly use NAT (Network Address Translation) to communicate with the Internet.

### C. Loopback Address

The loopback address is used by a device to communicate with itself.

Example:

```text
127.0.0.1
```

It is commonly known as localhost.

### D. APIPA Address

APIPA stands for Automatic Private IP Addressing.

If a Windows device cannot obtain an IPv4 address from a DHCP server, it may automatically assign itself an address in this range:

```text
169.254.0.0/16
```

---

## 4. IPv4 Address Classes

Traditionally, IPv4 addresses were divided into five classes.

| Class | First Octet Range | Purpose |
|---|---|---|
| A | 1–126 | Large networks |
| B | 128–191 | Medium networks |
| C | 192–223 | Small networks |
| D | 224–239 | Multicasting |
| E | 240–255 | Experimental and reserved |

Note: Classful addressing is largely obsolete. Modern networks use CIDR (Classless Inter-Domain Routing) for flexible IP allocation.

---

## 5. What is a Subnet Mask?

A subnet mask is used to identify the network portion and host portion of an IPv4 address.

Example:

```text
IP Address:  192.168.1.10
Subnet Mask: 255.255.255.0
```

Here:
- Network portion: 192.168.1
- Host portion: 10

A common subnet mask is:

```text
255.255.255.0
```

Its CIDR notation is `/24`.

---

## 6. What is IPv6?

IPv6 stands for Internet Protocol Version 6.

It was developed to overcome the limitation of IPv4 address availability.

IPv6 uses a 128-bit address instead of a 32-bit address.

It is represented using eight groups of hexadecimal numbers separated by colons.

### Example of IPv6 Address

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

Each group contains 16 bits.

Therefore:

16 × 8 = 128 bits.

### Features of IPv6

- Uses 128-bit addressing.
- Provides a much larger address space.
- Uses hexadecimal notation.
- Supports efficient routing and address allocation.
- Does not use broadcast; it uses multicast and anycast instead.
- Supports automatic address configuration.
- Simplifies packet header processing compared with IPv4.

---

## 7. Types of IPv6 Addresses

### A. Unicast Address

A unicast address identifies a single network interface.

Data sent to a unicast address is delivered to that interface.

### B. Multicast Address

A multicast address identifies a group of network interfaces.

Data sent to a multicast address is delivered to members of that group.

### C. Anycast Address

An anycast address is assigned to multiple interfaces.

Data is delivered to one of the interfaces, generally the nearest according to routing.

### D. Link-Local Address

Link-local addresses are used for communication within the same local network link.

IPv6 link-local addresses use the range:

```text
FE80::/10
```

### E. Loopback Address

The IPv6 loopback address is:

```text
::1
```

It allows a device to communicate with itself.

---

## 8. IPv6 Address Shortening

IPv6 addresses can be shortened by removing unnecessary zeros.

Two main rules are used:

1. Leading zeros in a group can be removed.
2. One consecutive sequence of zero groups can be replaced with `::` (only once in an address).

Example:

Full IPv6 address:

```text
2001:0db8:0000:0000:0000:0000:0000:0001
```

Shortened IPv6 address:

```text
2001:db
