TCP vs UDP

## 1. Introduction

TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are two important protocols of the Transport Layer in the TCP/IP model.

They are responsible for communication between applications running on different devices over a network.

- **TCP:** Provides reliable and ordered data transmission.
- **UDP:** Provides fast, connectionless communication without guaranteeing delivery.

Both protocols use port numbers to identify applications and services.

---

## 2. TCP (Transmission Control Protocol)

TCP is a connection-oriented protocol that provides reliable communication between devices.

It ensures that data reaches the destination correctly and in the proper order.

### Features of TCP

- Connection-oriented communication.
- Reliable data transmission.
- Maintains the correct order of data.
- Uses acknowledgements to confirm received data.
- Retransmits lost data.
- Provides error checking.
- Supports flow control and congestion control.

### How TCP Works

TCP establishes a connection using a process called the **Three-Way Handshake**.

1. **SYN:** Client sends a connection request to the server.
2. **SYN-ACK:** Server acknowledges the request and responds.
3. **ACK:** Client acknowledges the server's response.

After the three-way handshake, the connection is established and data transmission begins.

### Examples of TCP Usage

- Web browsing (HTTP/1.1 and HTTP/2)
- File transfers
- Email communication
- SSH remote access

---

## 3. UDP (User Datagram Protocol)

UDP is a connectionless protocol that allows devices to send data without establishing a connection beforehand.

Unlike TCP, UDP does not guarantee that data will reach its destination or arrive in the correct order.

### Features of UDP

- Connectionless communication.
- Faster transmission in many applications due to lower overhead.
- No delivery guarantee.
- No built-in retransmission.
- No built-in packet ordering.
- Low protocol overhead.
- Suitable for real-time communication.

### How UDP Works

1. Sender sends data in the form of datagrams.
2. Receiver receives the datagrams if they successfully reach it.
3. UDP does not wait for acknowledgements.
4. Lost datagrams are not automatically retransmitted by UDP.

### Examples of UDP Usage

- Online gaming
- Live video streaming
- Voice and video calls
- DNS queries
- DHCP

---

## 4. Difference Between TCP and UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable transmission | No delivery guarantee |
| Maintains data order | No ordering guarantee |
| Uses acknowledgements | No built-in acknowledgements |
| Retransmits lost data | No built-in retransmission |
| Higher protocol overhead | Lower protocol overhead |
| Generally higher latency | Generally lower latency |
| Supports flow control | No built-in flow control |
| Supports congestion control | No built-in congestion control |

---

## 5. Common TCP and UDP Port Numbers

A port number identifies a specific application or service running on a device.

| Port Number | Protocol | Service |
|---|---|---|
| 20, 21 | TCP | FTP |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67, 68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |

Note: These are common default ports. Some services can use additional ports or transport protocols.

---

## 6. TCP Three-Way Handshake

The TCP Three-Way Handshake is the process used to establish a connection between a client and a server.

**Steps:**

1. SYN – Client sends a connection request.
2. SYN-ACK – Server acknowledges and responds.
3. ACK – Client confirms the response.

**Diagram:**

```text
       CLIENT                 SERVER
          |                      |
          |------ SYN ---------->|
          |                      |
          |<---- SYN-ACK --------|
          |                      |
          |------ ACK ---------->|
          |                      |
          |   CONNECTION         |
          |    ESTABLISHED       |
```

---

## 7. TCP and UDP in Cybersecurity

Understanding TCP and UDP is important for network security, penetration testing and traffic analysis.

### TCP-Related Attacks

- **SYN Flood:** Attacker sends numerous SYN requests to overwhelm a server.
- **TCP Session Hijacking:** Attacker attempts to take control of an existing TCP session.
- **Port Scanning:** Identifying open TCP ports and available services.

### UDP-Related Attacks

- **UDP Flood:** Attacker overwhelms a target with excessive UDP packets.
- **UDP Amplification:** Attackers abuse UDP services to generate larger responses towards a victim.
- **DNS Attacks:** Attackers exploit weaknesses in DNS communication.

---

## 8. Practical Networking Tools

These tools help understand and analyse TCP and UDP communication.

### 1. Netstat

Displays active network connections and listening ports.

```cmd
netstat -ano
```

### 2. Ping

Tests network connectivity using ICMP.

```cmd
ping google.com
```

### 3. Nmap TCP Scan

Performs a TCP connect scan.

```bash
nmap -sT 192.168.1.1
```

### 4. Nmap UDP Scan

Performs a UDP port scan.

```bash
nmap -sU 192.168.1.1
```

### 5. Wireshark

Used to capture and analyse network packets, including TCP handshakes and UDP traffic.

Only scan systems and networks you own or have permission to test.

---

## 9. Summary

TCP and UDP are two major Transport Layer protocols in the TCP/IP model.

TCP provides reliable and ordered communication through acknowledgements, retransmissions and connection management.

UDP provides connectionless communication with lower overhead, making it useful for real-time applications.

Understanding both protocols is essential for networking, cybersecurity, penetration testing and network traffic analysis.
