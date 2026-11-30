# DHCP (Dynamic Host Configuration Protocol)

## 1. What is DHCP?

DHCP stands for **Dynamic Host Configuration Protocol**.

It is a network protocol that automatically assigns IP addresses and other network configuration details to devices connected to a network.

DHCP provides:
- IP address
- Subnet mask
- Default gateway
- DNS server address
- Lease duration

**In simple words:** DHCP allows devices to connect to a network without manually configuring their IP addresses.

## 2. Why is DHCP Important?

1. Automatically assigns IP addresses to devices.
2. Reduces manual network configuration.
3. Helps prevent IP address conflicts.
4. Makes network management easier.
5. Allows IP addresses to be reused after leases expire.

## 3. How DHCP Works (DORA Process)

DHCP uses a four-step process called **DORA**.

DORA stands for:

1. Discover
2. Offer
3. Request
4. Acknowledge

### Step 1: Discover

When a device connects to a network, it broadcasts a DHCP Discover message to find available DHCP servers.

### Step 2: Offer

The DHCP server responds with a DHCP Offer containing a proposed IP address and other network configuration details.

### Step 3: Request

The client sends a DHCP Request message to indicate that it wants to use the offered IP address.

### Step 4: Acknowledge

The DHCP server sends a DHCP Acknowledgment (ACK), confirming the IP address lease.

### DORA Diagram

```text
       DHCP CLIENT                 DHCP SERVER
            |                           |
            |------ DISCOVER ---------->|
            |                           |
            |<------- OFFER ------------|
            |                           |
            |------ REQUEST ----------->|
            |                           |
            |<------- ACK ---------------|
            |                           |
            |                     IP Assigned
```

## 4. DHCP Ports and Protocols

DHCP for IPv4 uses UDP.

- UDP Port 67: DHCP Server
- UDP Port 68: DHCP Client

The client sends requests from port 68 to the server on port 67.

## 5. Types of DHCP IP Allocation

### 1. Dynamic Allocation
- DHCP automatically assigns an available IP address.
- The address is assigned for a limited lease period.
- The address may change when the lease is renewed.

### 2. Automatic Allocation
- DHCP automatically assigns an available IP address.
- The address is generally assigned permanently to that client.

### 3. Manual Allocation (Reservation)
- The administrator reserves a specific IP address for a device.
- The DHCP server identifies the device using its MAC address or client identifier.
- The device receives the reserved IP address whenever it requests DHCP configuration.

## 6. What is a DHCP Lease?

A DHCP lease is the period during which a client is allowed to use an IP address assigned by a DHCP server.

For example, if a DHCP server assigns an IP address with a lease time of 24 hours, the client can use that address during the lease period.

Before the lease expires, the client normally attempts to renew it.

## 7. What Happens When DHCP Is Not Available?

If a device cannot contact a DHCP server, it may fail to obtain normal network configuration.

On many IPv4 systems, the device may automatically assign itself a link-local IP address from:

**169.254.0.0/16**

This is called APIPA (Automatic Private IP Addressing) on Windows.

A link-local address generally does not provide normal internet connectivity through a router.

## 8. DHCP in Cybersecurity

DHCP can be misused by attackers to interfere with network configuration.

### 1. Rogue DHCP Server
An unauthorized DHCP server provides incorrect network settings to devices. It may assign a malicious DNS server or default gateway.

### 2. DHCP Starvation Attack
An attacker sends many DHCP requests using different fake client identifiers to exhaust the available IP address pool.

### 3. DHCP Spoofing
An attacker uses a fake DHCP server to provide malicious network configuration to clients.

### Protection Methods
- Enable DHCP snooping on supported network switches.
- Monitor unauthorized DHCP servers.
- Use network segmentation.
- Configure switch port security where appropriate.

## 9. Practical DHCP Commands

### Windows

View complete IP configuration:

```bash
ipconfig /all
```

Release the current DHCP-assigned IPv4 address:

```bash
ipconfig /release
```

Request a new DHCP configuration:

```bash
ipconfig /renew
```

### Linux

View IP addresses:

```bash
ip addr
```

View routing information:

```bash
ip route
```

## 10. DHCP Analysis Using Wireshark

Wireshark can capture and analyze DHCP traffic.

Steps:

1. Open Wireshark.
2. Select your active network interface.
3. Start capturing packets.
4. Run `ipconfig /renew` on Windows.
5. Apply the display filter:

```text
dhcp
```

You can observe:
- DHCP Discover
- DHCP Offer
- DHCP Request
- DHCP ACK
- Assigned IP address
- DHCP server address
- Lease duration

## 11. Important Points to Remember

- DHCP stands for Dynamic Host Configuration Protocol.
- It automatically assigns IP addresses.
- DHCP uses UDP ports 67 and 68 for IPv4.
- DORA stands for Discover, Offer, Request and Acknowledge.
- A DHCP lease defines how long an IP address can be used.
- DHCP supports dynamic, automatic and manual allocation.
- APIPA uses the IPv4 link-local range 169.254.0.0/16.
- DHCP starvation and rogue DHCP servers are security threats.

## Conclusion

DHCP is an important networking protocol that automatically assigns IP addresses and other network configuration details to devices. Understanding DHCP, the DORA process, IP allocation and DHCP-related attacks is essential for networking and cybersecurity.
