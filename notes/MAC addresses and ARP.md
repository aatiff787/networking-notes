# MAC Addresses and ARP

## 1. What is a MAC Address?

MAC stands for Media Access Control.

A MAC address is a hardware address used to identify a network interface on a local network.

It operates at the Data Link Layer (Layer 2) of the OSI model.

MAC addresses are generally assigned to network interfaces by their manufacturers.

### Example of a MAC Address

```text
00:1A:2B:3C:4D:5E
```

A MAC address is normally 48 bits (6 bytes) long and is represented using hexadecimal numbers.

### Structure of a MAC Address

A standard 48-bit MAC address contains two parts:

1. **OUI (Organizationally Unique Identifier):** The first 24 bits identify the organization assigned the address block.
2. **Device Identifier:** The remaining 24 bits identify the network interface within that block.

Example:

```text
00:1A:2B:3C:4D:5E
|----------|------|
    OUI     Device
            Identifier
```

### Features of MAC Addresses

- Usually 48 bits long.
- Represented in hexadecimal format.
- Used for communication within a local network.
- Operates at Layer 2 of the OSI model.
- Assigned to network interfaces.
- Can be changed or spoofed through software in many devices.

---

## 2. Types of MAC Addresses

### 1. Unicast MAC Address

Identifies a single network interface.

Frames sent to a unicast MAC address are intended for one specific interface.

### 2. Multicast MAC Address

Identifies a group of network interfaces.

Frames sent to a multicast MAC address can be received by multiple members of that group.

### 3. Broadcast MAC Address

Used to send frames to all devices on the local Layer 2 network.

The broadcast MAC address is:

```text
FF:FF:FF:FF:FF:FF
```

---

## 3. MAC Address vs IP Address

MAC addresses and IP addresses are both used in networking, but they perform different functions.

| MAC Address | IP Address |
|---|---|
| Hardware address of a network interface | Logical network address |
| Operates at OSI Layer 2 | Operates at OSI Layer 3 |
| Used for local network delivery | Used for communication across networks |
| Usually 48 bits for standard MAC addresses | IPv4 uses 32 bits; IPv6 uses 128 bits |
| Written in hexadecimal | IPv4 uses decimal; IPv6 uses hexadecimal |
| Used by switches | Used by routers |

### Example

```text
IP Address:  192.168.1.10
MAC Address: 00:1A:2B:3C:4D:5E
```

An IP address helps identify the destination network and host, while the MAC address is used to deliver an Ethernet frame across a local network link.

---

## 4. What is ARP?

ARP stands for Address Resolution Protocol.

ARP is used in IPv4 networks to find the MAC address associated with a known IPv4 address on the local network.

It allows devices to communicate with each other using MAC addresses when sending Ethernet frames.

### Why is ARP Needed?

IP addresses are used for logical addressing, while MAC addresses are used for local network delivery.

When a device wants to communicate with another device on the same local network, it needs the destination MAC address.

ARP helps find that MAC address.

---

## 5. How ARP Works

Suppose Computer A wants to communicate with Computer B.

Computer A knows the IP address of Computer B but does not know its MAC address.

ARP works in the following steps:

### Step 1: ARP Request

Computer A broadcasts an ARP request asking:

"Who has IP address 192.168.1.20?"

### Step 2: ARP Reply

Computer B recognizes its IP address and sends an ARP reply containing its MAC address.

### Step 3: ARP Cache

Computer A stores the IP-to-MAC mapping in its ARP cache for future communication.

### Step 4: Data Transmission

Computer A can now send Ethernet frames to Computer B using its MAC address.

### ARP Communication Diagram

```text
       COMPUTER A
       IP: 192.168.1.10
       MAC: AA:AA:AA:AA:AA:AA
              |
              |
       ARP REQUEST
       Who has 192.168.1.20?
              |
              |
       LOCAL NETWORK
              |
              |
       COMPUTER B
       IP: 192.168.1.20
       MAC: BB:BB:BB:BB:BB:BB
              |
              |
         ARP REPLY
       192.168.1.20 is
       BB:BB:BB:BB:BB:BB
```

---

## 6. What is an ARP Cache?

An ARP cache is a table that temporarily stores mappings between IPv4 addresses and MAC addresses.

It helps devices avoid sending repeated ARP requests for addresses they have recently resolved.

### Example of ARP Cache

| IP Address | MAC Address |
|---|---|
| 192.168.1.1 | AA:BB:CC:DD:EE:01 |
| 192.168.1.10 | AA:BB:CC:DD:EE:02 |
| 192.168.1.20 | AA:BB:CC:DD:EE:03 |

The entries are maintained for a limited period and may expire or be refreshed.

---

## 7. Types of ARP Messages

### 1. ARP Request

A broadcast message sent to find the MAC address associated with an IPv4 address.

### 2. ARP Reply

A response containing the MAC address associated with the requested IPv4 address.

### 3. Gratuitous ARP

An ARP message sent by a device to announce or check its own IPv4-to-MAC address mapping.

It can help detect duplicate IP addresses and update other devices' ARP caches.

---

## 8. What is ARP Spoofing?

ARP Spoofing is a network attack in which an attacker sends fake ARP messages to associate their MAC address with another device's IP address.

This can cause network traffic to be sent to the attacker's device instead of the intended destination.

### How ARP Spoofing Works

1. Attacker connects to the same local network as the victim.
2. Attacker sends fake ARP messages.
3. Victim's ARP cache may be updated with incorrect information.
4. Network traffic may be redirected to the attacker.
5. The attacker may attempt to intercept or modify communication.

### Effects of ARP Spoofing

- Man-in-the-Middle (MITM) attacks.
- Traffic interception.
- Data manipulation.
- Network communication disruption.
- Session theft in vulnerable situations.

### Prevention of ARP Spoofing

- Use Dynamic ARP Inspection (DAI) on supported switches.
- Use network segmentation.
- Monitor unusual ARP activity.
- Use encrypted protocols such as HTTPS and SSH.
- Configure static ARP entries for selected critical systems where appropriate.

---

## 9. Practical Commands

### 1. View ARP Cache (Windows)

```cmd
arp -a
```

Displays the current ARP cache entries.

### 2. Delete ARP Cache Entries

```cmd
arp -d *
```

Deletes dynamic ARP cache entries where permitted.

### 3. Display Network Configuration

```cmd
ipconfig /all
```

Displays network adapter details, including physical addresses (MAC addresses).

### 4. View Network Connections

```cmd
netstat -ano
```

Displays active network connections and listening ports.

### 5. Capture ARP Packets Using Wireshark

1. Open Wireshark.
2. Select your active network interface.
3. Start capturing packets.
4. Enter the following display filter:

```text
arp
```

5. Observe ARP requests and replies.

---

## 10. Importance of MAC Addresses and ARP in Cybersecurity

Understanding MAC addresses and ARP is important for network security.

- **Network Discovery:** Helps identify devices on a local network.
- **ARP Spoofing Detection:** Helps detect suspicious IP-to-MAC mappings.
- **Packet Analysis:** Wireshark can capture and analyse ARP traffic.
- **Network Troubleshooting:** Helps identify local network communication problems.
- **MITM Attack Prevention:** Understanding ARP attacks helps security professionals protect local networks.

---

## 11. Summary

A MAC address is a hardware address used to identify a network interface on a local network.

ARP (Address Resolution Protocol) is used in IPv4 networks to resolve an IP address into its corresponding MAC address on the local network.

ARP plays an important role in local network communication.

Understanding MAC addresses and ARP is essential for learning network security, packet analysis and identifying attacks such as ARP Spoofing.
