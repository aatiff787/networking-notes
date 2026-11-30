# TCP Three-Way Handshake and Connection Termination

## 1. What is TCP?

TCP stands for **Transmission Control Protocol**.

It is a connection-oriented transport layer protocol that establishes a reliable connection between two devices before transferring data.

TCP provides:
- Reliable data delivery
- Ordered data transmission
- Error detection
- Acknowledgments
- Retransmission of lost data
- Flow and congestion control

## 2. What is the TCP Three-Way Handshake?

The TCP three-way handshake is the process used to establish a connection between a client and a server before data transmission begins.

It consists of three steps:

1. SYN
2. SYN-ACK
3. ACK

## 3. Steps of the Three-Way Handshake

### Step 1: SYN (Synchronize)

- The client sends a SYN packet to the server.
- It requests to establish a TCP connection.
- It includes the client's initial sequence number.

### Step 2: SYN-ACK (Synchronize-Acknowledge)

- The server receives the SYN packet.
- It responds with a SYN-ACK packet.
- It acknowledges the client's sequence number.
- It also sends its own initial sequence number.

### Step 3: ACK (Acknowledge)

- The client receives the SYN-ACK packet.
- It sends an ACK packet to acknowledge the server's sequence number.
- The TCP connection is now established.
- Data transmission can begin.

## 4. Three-Way Handshake Diagram

```text
          CLIENT                       SERVER
             |                            |
             |-------- SYN -------------->|
             |                            |
             |<------ SYN + ACK ----------|
             |                            |
             |-------- ACK -------------->|
             |                            |
             |                     Connection
             |                      Established
```

## 5. Understanding Sequence and Acknowledgment Numbers

TCP uses sequence numbers and acknowledgment numbers to track data transmission.

Example:

- Client sends SYN with sequence number 100.
- Server responds with SYN-ACK, sequence number 300 and acknowledgment number 101.
- Client sends ACK with acknowledgment number 301.

The acknowledgment number indicates the next sequence number expected.

**Important:** A SYN flag consumes one sequence number, even though it does not carry application data.

## 6. What is TCP Connection Termination?

TCP connection termination is the process of closing an established TCP connection after data transmission is completed.

TCP normally uses a four-step process called the **Four-Way Handshake**.

It uses the FIN and ACK flags.

## 7. Steps of TCP Connection Termination

### Step 1: FIN

- The client sends a FIN packet to the server.
- It indicates that the client has finished sending data.

### Step 2: ACK

- The server receives the FIN packet.
- It sends an ACK to acknowledge the client's request to close its sending direction.
- The connection is now half-closed: the server may still send data.

### Step 3: FIN

- When the server has finished sending its remaining data, it sends a FIN packet to the client.
- It indicates that the server is ready to close its sending direction.

### Step 4: ACK

- The client receives the FIN packet.
- It sends an ACK to acknowledge it.
- The connection is closed after the TCP closing process completes.

## 8. TCP Connection Termination Diagram

```text
          CLIENT                       SERVER
             |                            |
             |-------- FIN -------------->|
             |                            |
             |<------- ACK ---------------|
             |                            |
             |<------- FIN ---------------|
             |                            |
             |-------- ACK -------------->|
             |                            |
             |                    Connection
             |                       Closed
```

## 9. What is TIME_WAIT?

TIME_WAIT is a TCP state that the active closer normally enters after sending the final ACK.

Its purpose is:

1. To allow retransmission of the final ACK if the other side retransmits its FIN.
2. To allow delayed packets from the old connection to expire before the same connection identifiers are reused.

The TIME_WAIT state usually lasts for twice the Maximum Segment Lifetime (2MSL).

## 10. TCP Flags Used in Connection Management

| Flag | Full Form | Purpose |
|---|---|---|
| SYN | Synchronize | Establishes a TCP connection |
| ACK | Acknowledgment | Acknowledges received data or control information |
| FIN | Finish | Closes one direction of a TCP connection |
| RST | Reset | Resets or aborts a TCP connection |

## 11. TCP Handshake in Cybersecurity

Understanding the TCP handshake is useful in cybersecurity and network analysis.

### 1. SYN Flood Attack

- An attacker sends a large number of SYN packets to a server.
- The server allocates resources while waiting for the handshake to complete.
- The attacker may not complete the connections.
- This can exhaust server resources and cause a denial of service.

### 2. Port Scanning

Tools such as Nmap use TCP connection behavior to identify open, closed and filtered ports.

For example, a TCP SYN scan sends SYN packets and analyzes the responses without completing the normal three-way handshake for every open port.

### 3. Packet Analysis

Wireshark can be used to inspect:
- SYN packets
- SYN-ACK packets
- ACK packets
- FIN packets
- RST packets

This helps identify connection attempts, successful handshakes and connection termination.

## 12. Practical Wireshark Filters

Use these display filters to inspect TCP traffic.

Find SYN packets:

```text
tcp.flags.syn == 1
```

Find SYN-ACK packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Find FIN packets:

```text
tcp.flags.fin == 1
```

Find RST packets:

```text
tcp.flags.reset == 1
```

## 13. Important Points to Remember

- TCP is a connection-oriented protocol.
- TCP uses a three-way handshake to establish connections.
- SYN, SYN-ACK and ACK are the three handshake steps.
- TCP normally uses a four-way handshake for graceful connection termination.
- FIN is used to close a direction of communication.
- ACK acknowledges received information.
- TIME_WAIT helps ensure reliable connection termination.
- RST is used to reset or abort a connection.
- SYN flood is a common TCP-based denial-of-service attack.

## Conclusion

The TCP three-way handshake establishes a reliable connection between a client and server using SYN, SYN-ACK and ACK packets. TCP connection termination normally uses FIN and ACK packets in a four-step process. Understanding these mechanisms is important for networking, troubleshooting and cybersecurity.
