# Lecture (Mod 9)

# Module 9 – Network Security

## Vocab
* Network Topology: The arrangement of devices and connections in a network.
* Protocol: A set of rules that standardizes communication between devices.
* PAN: Personal Area Network, such as a Bluetooth connection.
* LAN: Local Area Network connecting devices in a limited area.
* MAN: Metropolitan Area Network covering a city.
* WAN: Wide Area Network connecting multiple LANs.
* Vulnerability: A weakness in a network or device.
* Threat: Something that could exploit a vulnerability or harm an asset.
* Attack: An unauthorized action intended to cause damage or breach security.
* Reconnaissance: Gathering information about a network before an attack.
* DoS: Denial of Service; one source overwhelms a system or network.
* DDoS: Distributed Denial of Service; multiple sources overwhelm a system or network.
* SYN Flood: Sends large numbers of incomplete connection requests to consume resources.
* TTL Flood: Manipulates the IP Time to Live field to overwhelm a system.
* AITM/MITM: Adversary-in-the-Middle attack; intercepts communication between two parties.
* Spoofing: Using a fake source or destination address.
* Tunneling: Bypassing network traffic controls.
* Session Hijacking: Taking over a valid session between a user and server.
* Defense in Depth: Using multiple layers of security to protect a network.

## Notes

### Networking Fundamentals
* Networks transfer data between devices.
* Main components include data, hosts/receivers, transmission media (wired or wireless), and protocols.
* Common topologies:
  * Bus: Devices share a single cable.
  * Ring: Devices form a circular path for traffic.
  * Star: A central device manages network traffic.
  * Mesh: Uses redundant connections.
  * Hybrid: Combines multiple topology types.
* Network types include PAN, LAN, MAN, and WAN.

### Network Threats and Vulnerabilities
* Internal threats can include employees and outdated security.
* External threats can include nation-states and cybercriminals.
* Common vulnerabilities include networking devices, security devices, protocols, weak policies, and improper configurations.
* Common protocols include HTTP, HTTPS, DNS, SSH, and SMTP.
* TCP provides guaranteed delivery; UDP is faster.
* The TCP three-way handshake establishes a connection:
  1. SYN: Requests a connection.
  2. SYN/ACK: Responds to the request.
  3. ACK: Confirms the connection.

### Reconnaissance and Network Attacks
* Attackers gather information about network layout, hardware, software, configurations, open ports, services, and vulnerabilities.
* DoS attacks use one source to disrupt access to a network or service.
* DDoS attacks use multiple sources, often botnet computers, to overwhelm a target.
* SYN floods consume resources with large numbers of connection requests.
* TTL floods manipulate the IP Time to Live field and may force frequent routing updates.
* Smurf attacks use spoofed source addresses and broadcast traffic to overwhelm a target.
* AITM/MITM attacks exploit weak encryption to intercept, read, delete, or alter communications.
* Spoofing falsifies network addresses; tunneling bypasses traffic controls; session hijacking takes over an existing session.

### Network Protection
* Use defense in depth with firewalls, network segmentation, subnets, and VLANs.
* Apply session management and use administrator accounts only for administrative tasks.
* Change default configurations.
* Create and enforce clear security policies, including password requirements.
* Train users and employees to recognize and avoid phishing emails.

# Reading

# Chapter 10 – Firewalls

## Vocab

* Firewall: Controls network traffic to prevent unauthorized access.
* Packet Filtering: Allows or blocks packets based on rules.
* Stateful Packet Filtering: Tracks active connections to determine which packets are allowed.
* Application Gateway: A proxy that inspects traffic at the application layer.
* NAT: Translates network addresses to help protect internal network details.
* DMZ: A separate network area for public-facing servers.
* Bastion Host: A firewall placed between an internal and external network.
* Personal Firewall: Software that protects an individual computer.

## Notes

### Firewall Basics

* Firewalls filter traffic between trusted and untrusted networks.
* Basic functions include packet filtering, stateful packet filtering, and application gateways.
* Packet filtering checks packet information; stateful filtering also tracks connection states.
* Application gateways inspect application data but require more processing power.
* Firewalls may not detect malicious code hidden inside packet contents.

### Firewall Deployment

* A DMZ separates public-facing servers from the private internal network.
* Common DMZ services include web servers, mail servers, and DNS servers.
* NAT helps protect internal network details from external parties.
* Personal firewalls control incoming and outgoing traffic on individual systems.

### Best Practices

* Deny traffic by default and allow only necessary services.
* Change default passwords and keep firewall software updated.
* Enable logging and regularly audit firewall rules.
* Use firewalls alongside IDS, antivirus, and other security tools.

# Chapter 11 – Intrusion Detection and Prevention Systems

## Vocab

* IDS: Detects suspicious activity and generates alerts.
* IPS: Detects and actively blocks or prevents intrusions.
* IDPS: Combines intrusion detection and prevention.
* HIDS: Monitors activity on an individual host.
* NIDS: Monitors network traffic for attacks.
* Signature-Based Detection: Identifies known threats using threat patterns.
* Anomaly-Based Detection: Identifies activity that differs from normal behavior.
* Stateful Protocol Analysis: Checks whether protocol behavior follows expected standards.
* Baseline: A profile of normal system or network behavior.
* False Positive: Safe activity incorrectly identified as malicious.
* False Negative: Malicious activity incorrectly identified as safe.
* Protocol Anomaly: Unusual or incorrect protocol behavior.
* Statistical Anomaly: Unusual traffic patterns or volumes.
* Sensor: Monitors network traffic or system activity.

## Notes

### IDS vs. IPS

* IDS detects suspicious activity and alerts administrators.
* IPS can block malicious packets or connections in real time.
* IDS is generally passive; IPS is usually placed in-line.
* IDS/IPS complements firewalls and antivirus software by inspecting packet contents.
* In-line devices can affect network performance or block legitimate traffic if they generate false positives.

### Types of IDS

* HIDS monitors a single host, including logs, applications, and file integrity.
* NIDS monitors network traffic and can detect attacks such as reconnaissance and DoS.
* HIDS uses host resources; NIDS sensors require processing power and can produce false positives.

### Detection Methods

* **Signature-based:** Matches traffic against known threat patterns. It detects known threats but requires frequent updates.
* **Anomaly-based:** Compares traffic against a baseline to identify unusual behavior. It can detect unknown threats but may generate false positives.
* **Stateful protocol analysis:** Tracks protocol states and compares behavior with expected standards. It can be resource-intensive and may miss attacks that follow accepted protocol behavior.

### Common Attacks and Anomalies

* Protocol anomalies include unusual TCP flags, incorrect fragmentation, and invalid protocol behavior.
* Statistical anomalies include unusually high traffic volumes.
* SYN floods, UDP floods, and other DoS/DDoS attacks can be detected through traffic analysis.
* IDS/IPS can detect reconnaissance and other network attacks.

### Deployment and Management

* Tap mode copies traffic for monitoring.
* In-line mode lets a sensor block malicious traffic before it reaches its destination.
* Sensors, databases, and management consoles work together to detect, record, and respond to threats.
* Keep threat signatures and software patches updated.
* Logging, good baselines, and appropriate thresholds help improve detection and reduce false positives.
