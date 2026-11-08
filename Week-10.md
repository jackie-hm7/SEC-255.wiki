# Lecture (Mod 8)
# Module 8 – Virtual Private Networks

## Vocab
* VPN (Virtual Private Network): Creates a secure virtual tunnel through the internet between networks or remote users.
* Dedicated leased line: Private, non-shared WAN connection; expensive.
* Remote Access VPN: Connects an individual user to an organization's LAN (host-to-site).
* Site-to-Site VPN: Connects two LANs through the internet using VPN gateways.
* Intranet VPN: Connects different locations within the same organization.
* Extranet VPN: Connects separate organizations with limited access to shared resources.
* Tunneling: Encapsulating one type of data packet inside another.
* IPSec: Protocol suite providing authentication, integrity, encryption, and key management.
* AH (Authentication Header): Provides authentication and data integrity.
* ESP (Encapsulating Security Payload): Provides data encryption.
* IKE (Internet Key Exchange): Negotiates and exchanges keys for IPSec.
* Security Association (SA): Defines the security protocols, keys, and algorithms used for a connection.

## Notes
* Organizations connect networks using dedicated leased lines or shared public network connections.
* VPNs protect data sent over public networks by encrypting it inside a virtual tunnel.
* VPNs provide:
  * Confidentiality through encryption.
  * Integrity and authenticity.
  * They do not directly impact availability.
* VPN advantages:
  * Lower costs than dedicated lines.
  * Secure remote access.
  * Easy integration.
  * Connections with outside organizations.
  * Low maintenance.
* Remote Access VPN:
  * Individual users connect to the organization's LAN using a VPN client.
* Site-to-Site VPN:
  * Connects two LANs through VPN gateways.
  * Gateways handle authentication, encryption, traffic, and integrity.
* VPNs and firewalls can be combined so only authorized users and applications access information.
* VPN protocols use two phases:
  * Establish a secure connection, authenticate both parties, and exchange keys.
  * Transfer encrypted data between the parties.
* Secure VPN protocols should support tunneling, authentication, integrity, encryption, and anti-replay services.
* Anti-replay services use unique sequence numbers to prevent attackers from reusing intercepted packets.
* VPN technologies include IPSec, PPTP, L2TP, GRE, MPLS, L2F, and SSL/TLS.
* PPTP:
  * Allows PPP packets to travel through IP networks.
  * Considered obsolete because of serious security vulnerabilities.
* L2TP:
  * Creates a tunnel and session but does not provide authentication or encryption by itself.
  * Commonly paired with IPSec for security.
* IPSec:
  * Provides network-layer security.
  * Uses AH and ESP.
  * Supports tunnel mode and transport mode.
* AH provides authentication and integrity.
* ESP provides encryption and can be used alone or with AH.
* IKE uses asymmetric keys to establish a secure connection, then exchanges a shared symmetric key for IPSec.
* VPNs are commonly used for remote work, travel, and privacy. Using multiple VPNs can increase security but reduce network speed.

# Lecture (Chapter 9)
# Chapter 9 – Understanding Networks and Network Security

## Vocab
* Network: Connects two or more computers to communicate or exchange information.
* Networking: Sharing resources within a network.
* Protocol: Rules that allow devices to communicate.
* Topology: Physical or logical layout of a network.
* LAN: Local Area Network; covers a small area, such as a school or office.
* MAN: Metropolitan Area Network; covers a city or metropolitan area.
* WAN: Wide Area Network; connects LANs across large distances.
* Internetworking: Connecting different networks so they can share information.
* OSI Model: Seven-layer model describing network communication.
* TCP/IP Model: Four-layer model used for internet communication.
* Encapsulation: Wrapping data with information from each network layer.
* Vulnerability: Weakness in a network or device.
* Threat: Something that could exploit a vulnerability.
* Attack: Unauthorized action intended to damage or compromise a network.
* Reconnaissance: Gathering information about a network before an attack.
* DoS: Denial of Service; makes network resources unavailable.
* DDoS: Distributed Denial of Service; uses multiple systems to overwhelm a target.
* Spoofing: Falsifying an address or identity to appear legitimate.
* Session Hijacking: Taking over an existing user-to-server session.

## Notes

### Networking Fundamentals
* Computer communication requires:
  * Message: Information being sent.
  * Host: Sender.
  * Receiver: Destination.
  * Medium: Communication channel, such as wire, fiber, or wireless.
  * Protocol: Rules for communication.
* Network topology describes how devices are connected.
  * Bus: Devices share one line; damage to the line can bring down the network.
  * Ring: Devices connect in a circle; one device failure can break the ring.
  * Star/Y: Devices connect through a central hub; hub failure can bring down the network.
* Network types:
  * LAN: Small geographical area.
  * MAN: City-wide area.
  * WAN: Connects geographically separated LANs.

### Network Models
* OSI has seven layers:
  1. Application: Network services such as email, web, and file transfers.
  2. Presentation: Data formatting, compression, and encryption.
  3. Session: Establishes, manages, and ends connections.
  4. Transport: Reliable delivery, error checking, and flow control.
  5. Network: Routes data between devices.
  6. Data Link: Handles frames, media access, and error checking.
  7. Physical: Transmits bits over physical media.
* TCP/IP has four layers:
  * Application: Combines OSI Application, Presentation, and Session.
  * TCP: Breaks data into segments and helps ensure reliable delivery.
  * IP: Routes packets using IP addresses.
  * Network Access: Combines OSI Data Link and Physical functions.
* Encapsulation adds information as data moves down the layers. The receiving device removes that information as data moves back up.
* Layered models make network communication easier to design, develop, troubleshoot, and standardize.
* IETF maintains internet protocols and standards.

### Network Vulnerabilities and Threats
* Three main vulnerability categories:
  * Security policy weaknesses: Users or organizations fail to follow security policies.
  * Technology weaknesses: Vulnerabilities in hardware, software, or network devices.
  * Configuration weaknesses: Weak passwords, default settings, open services, or incorrectly configured devices.
* Threats:
  * Internal: Come from people inside an organization who already have access.
  * External: Come from outside the organization.
  * Structured: More skilled and organized attackers.
  * Unstructured: Less experienced individuals using publicly available tools.

### Network Attacks
* Reconnaissance:
  * Information gathering before an attack.
  * Methods include sniffing, pinging, banner grabbing, and port scanning.
* DoS/DDoS:
  * Overwhelms a network or device so legitimate users cannot access services.
  * DoS comes from one source; DDoS uses multiple compromised systems.
* Common DoS attacks:
  * Ping of Death: Uses oversized IP packets.
  * TCP SYN Flood: Sends repeated connection requests that consume server resources.
  * Email Bombing: Sends large amounts of email to overwhelm an email server.
  * Teardrop: Uses fragmented packets that can cause problems when reassembled.
  * Smurf: Floods a system with spoofed ICMP ping messages.
* Other network attacks:
  * IP spoofing: Fakes an IP address to appear to be a trusted device.
  * ARP spoofing: Maps an incorrect MAC address to an IP address.
  * DNS spoofing: Changes DNS cache mappings.
  * HTTP tunneling: Can bypass firewall controls to send information outside a network.
  * SSH tunneling: Can be misused to access a network or bypass controls.
  * Session hijacking: Takes over an existing connection.
  * Backdoors: Hidden access methods that can be exploited by attackers.

### Protecting Networks
* Harden network equipment with secure configurations and updates.
* Replace default passwords with strong passwords.
* Use defense in depth, including firewalls and network segmentation.
* Secure session IDs and set appropriate session timeouts.
* Use encrypted connections such as TLS and VPNs.
* Do not store passwords or sensitive information in cookies.
* Keep software and firmware updated.
* Create clear security policies and train employees.
* Use different passwords for different systems.
* Log out after completing sensitive work.
* Avoid suspicious email links.