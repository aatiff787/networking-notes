OSI Model (Open Systems Interconnection)

The OSI Model is a framework that explains how data travels from one computer to another over a network. It divides the communication process into 7 different layers, where each layer has its own job. Instead of doing everything at once, each layer handles one specific task and passes the data to the next layer.

Think of it like sending a package. First you write the message, then pack it, add the address, hand it to the delivery service, and finally it reaches the other person. Networking works in a somewhat similar way.

Why do we use the OSI Model?

The OSI model makes networking easier to understand and troubleshoot. If something goes wrong, we can identify which layer is causing the issue instead of checking the whole network.

For example:

If a network cable is damaged, the problem is usually in the Physical Layer.
If the IP address is wrong, it's mostly a Network Layer issue.
If a website isn't loading because of encryption or formatting problems, it could be related to the Presentation or Application Layer.
The 7 Layers of the OSI Model

1) Physical Layer (Layer 1)

This is the lowest layer of the OSI model. It is responsible for transmitting raw bits (0s and 1s) through cables, fiber optics, or wireless signals.

It mainly deals with:

Network cables
Connectors
Electrical signals
Hubs
Repeaters

Example: Plugging an Ethernet cable into your PC so the signals can travel.

2) Data Link Layer (Layer 2)

This layer makes sure data is transferred correctly between two devices on the same network. It also detects errors and uses MAC addresses to identify devices.

Main responsibilities:

MAC Addressing
Error detection
Frame creation
Switch communication

Device: Switch

3) Network Layer (Layer 3)

The Network Layer is responsible for finding the best path for data to reach another network. It uses IP addresses for routing.

Main responsibilities:

IP Addressing
Routing
Path selection

Device: Router

Example: When you send data from Mumbai to Delhi, routers decide which path the packets should take.

4) Transport Layer (Layer 4)

This layer ensures that data reaches the destination correctly. It breaks large data into smaller segments and reassembles them at the destination.

It mainly uses two protocols:

TCP – Reliable, checks if all data arrives correctly.
UDP – Faster but doesn't guarantee delivery.

Some common uses:

TCP → Websites, file downloads, emails
UDP → Online games, video calls, live streaming

5) Session Layer (Layer 5)

The Session Layer creates, manages, and ends communication sessions between two devices.

For example, when you log into a website, the session stays active until you log out or it times out.

6) Presentation Layer (Layer 6)

This layer prepares data so the application can understand it.

Its main functions are:

Encryption
Decryption
Compression
Data formatting

For example, HTTPS encryption happens with help from this layer before the data reaches the application.

7) Application Layer (Layer 7)

This is the layer closest to the user. It provides network services directly to applications that we use every day.

Some common protocols are:

HTTP / HTTPS
FTP
SMTP
DNS

Whenever you open a browser, send an email, or access cloud storage, you're interacting with the Application Layer.
