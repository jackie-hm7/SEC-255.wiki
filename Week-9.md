# Lecture (Mod 10)
# Module 10 – Firewalls

## Vocab
* Firewall: Filters network traffic based on security rules.
* Packet Filtering: Allows or denies packets based on their information.
* Stateful Packet Filtering: Tracks the state of network connections.
* Application Level Gateway (Proxy): Inspects traffic up to the application layer.
* DMZ: A staging area separating a trusted network from the Internet.
* IDS: Intrusion Detection System; monitors traffic for suspicious activity.
* IPS: Intrusion Prevention System; detects and responds to potential threats.
* ACL: Access Control List; rules that permit or deny network traffic.
* True Positive: Correctly identifies a threat.
* True Negative: Correctly identifies normal activity.
* False Positive: Incorrectly identifies normal activity as a threat.
* False Negative: Fails to identify an actual threat.
* Signature-Based Detection: Identifies known threats using their signatures.
* Anomaly-Based Detection: Identifies unusual activity by comparing it to normal behavior.

## Notes

### Network Security
* Closed Networks: Limit access to known machines.
* Open Networks: Allow flexible connections through the Internet, including VPNs for remote users and partner sites.
* Firewalls control incoming and outgoing traffic to protect networks.

### Firewall Functions
* Packet Filtering:
  * Checks packets against rules using IP addresses, protocols, ports, direction, and other packet information.
  * Stateless; does not remember previous packets.
* Stateful Packet Filtering:
  * Tracks the state of network connections.
* Application Level Gateways (Proxies):
  * Inspect traffic from the Data Link layer through the Application layer.
  * Prevent direct connections between internal and external networks.
  * Support user authentication but require more resources, operate slower, and may need separate proxies for different applications.

### Firewall Advantages and Limitations
* Packet filtering is simple to configure individually, widely available through ACLs, and can protect entire networks.
* Firewall rules require careful configuration and repeated testing.
* Stateless filtering can be vulnerable to spoofing attacks.

### Firewall Deployment
* Bastion Host: A single firewall placed between trusted and untrusted networks.
* DMZ: Separates the trusted network from the Internet and filters traffic between them.
* Multiple Firewalls: Provide additional control and security.

### Firewall Best Practices
* Block inbound traffic from unauthenticated systems.
* Block inbound ICMP and SNMP.
* Block inbound and outbound traffic using private addresses.
* Block traffic by default, then allow services as needed.
* Use logging and monitoring.
* Test firewall rules multiple times.

### Intrusion Detection and Prevention Systems (IDS/IPS)
* Host-Based IDS:
  * Software installed on individual systems.
  * Monitors one system but uses its resources and can create a single point of failure.
* Network-Based IDS:
  * Uses sensors to monitor network traffic and send alerts to a central IDS.
  * Provides greater network visibility but uses more bandwidth and can take longer to resolve false positives.

### Detection Methods
* Signature-Based:
  * Detects known threats.
  * Simplest detection method.
* Anomaly-Based:
  * Detects activity that differs from normal network behavior.
  * Requires a baseline profile of normal activity.
* Protocol Anomaly: Identifies unusual or incorrect protocol requests, formats, or behavior.
* Statistical Anomaly: Identifies unusual network traffic by comparing it to a baseline.

### IDS/IPS Responses and Deployment
* IPS can block packets, terminate network sessions, drop traffic from a source, or reconfigure a firewall.
* SPAN Mode: Monitors traffic through a switch's SPAN port.
* Tap Mode: Monitors traffic through a tap device.
* In-Line Mode: Sits directly in the path of network traffic and can monitor and respond to it.

---

# Lecture (Mod 3)
# Chapter 13 – Data Backups and Cloud Computing

## Vocab
* Data Backup: A copy of data used to restore information after loss or system failure.
* RAID: Redundant Array of Inexpensive Disks; uses multiple disks to improve performance and/or redundancy.
* Striping: Spreading data across multiple disks.
* Mirroring: Copying data onto another disk or server in real time.
* Parity: Information used to reconstruct lost data.
* SAN: Storage Area Network; provides shared storage and data recovery.
* Cloud Computing: Using applications, platforms, and infrastructure provided by a third party.
* Virtualization: Dividing physical hardware into multiple virtual machines.
* CAPEX: Upfront capital expenditure.
* OPEX: Ongoing operational expenses.
* SLA: Service Level Agreement; defines the services a cloud provider agrees to provide.
* Multi-tenant Environment: Multiple organizations sharing the same physical cloud infrastructure.

## Notes

### Data Backups
* Protect against data loss, corruption, and system failures.
* Help maintain data availability and integrity.
* Without backups, organizations risk permanently losing important information.

### Types of Backups
* Online Backups: Taken in real time.
* Near-line Backups: Taken close to real time, but with a delay.
* Offline Backups: Usually stored on tapes, external hard drives, or other media.
* Full Backup: Copies all data.
* Incremental Backup: Copies data changed since the last backup.
* Differential Backup: Copies data changed since the last full backup.
* On-site Storage: Backups stored at the organization's location.
* Off-site Storage: Backups stored at another location.

### Backup Automation
* Highly Automated: Online mechanisms such as RAID and server mirroring.
* Scheduled and Automated: Backups scheduled through systems like tape libraries.
* Manual: Backups performed by people according to a backup calendar.

### RAID Levels
* RAID 0: Uses striping to improve performance but provides no redundancy.
* RAID 1: Uses mirroring to copy data onto another disk.
* RAID 2: Rarely used.
* RAID 3 and 4: Use a separate parity drive.
* RAID 5: Distributes parity across multiple drives.
* RAID 6: Uses two-dimensional parity.
* RAID 10: Combines mirroring and striping.

### Other Fault Tolerance Mechanisms
* Server Clustering: Multiple servers work together so others can continue if one fails.
* Electronic Vaulting: Transfers data to an alternative system using batch transfers.
* Remote Journaling: Transfers data online as transactions happen.
* Server Mirroring: A secondary server copies the primary server's data and can take over if it fails.
* SANs: Provide shared storage, disk mirroring, and data recovery.

### Backup and Restoration
* Backup strategies depend on the importance of data and how much loss a business can tolerate.
* A typical strategy includes weekly full backups and daily incremental or differential backups.
* Backups should be checked to make sure they completed successfully.
* Restoration plans should be tested regularly.
* Backup media must be protected from physical damage.
* Backups should be encrypted and securely transferred.
* Backup policies should be updated when new systems are added.

### Cloud Computing
* Uses applications, platforms, and infrastructure provided by a third party.
* Usually follows a pay-as-you-use model.
* Resources can be increased or decreased as needed.
* Can reduce costs but introduces security and privacy concerns.

### Cloud Service Models
* Software as a Service (SaaS): Provides ready-to-use software over the internet.
* Platform as a Service (PaaS): Provides tools and platforms for developing and deploying applications.
* Infrastructure as a Service (IaaS): Provides computing resources such as servers, storage, and networks.

### Benefits of Cloud Computing
* Lower upfront costs.
* Flexible storage and computing resources.
* Less infrastructure maintenance for organizations.
* Resources can be added quickly.
* Redundancy can reduce single points of failure.
* Can make disaster recovery less expensive.
* Services can be accessed through web browsers and other devices.

### Cloud Computing Enablers
* Internet connectivity.
* Higher network bandwidth and reliability.
* Server virtualization.
* Cheaper and more reliable hardware.
* Hardware and software standardization.
* Advances in clustering and storage networks.

### Cloud Deployment Models
* Private Cloud: Used by one organization; provides more control and security.
* Public Cloud: Shared by many customers and available to the public.
* Community Cloud: Shared by organizations with similar goals or needs.
* Hybrid Cloud: Combines multiple types of cloud deployments.

### Cloud Security and Privacy
* Compliance: Data must follow legal and regulatory requirements.
* Shared Infrastructure: Multiple organizations use the same physical systems.
* Internet Dependence: Poor connections can prevent access to cloud services.
* Limited Control: Organizations have less control depending on the service model.
* Data Protection: Data could be exposed if it is not properly isolated or erased.
* Insider Threats: Employees with access could misuse their privileges.
* Virtualization Threats: Vulnerabilities in virtual machines or hypervisors can affect security.
* Encryption: Weak encryption or poorly protected keys can expose information.
* Physical Security: Cloud data centers must be protected.

### Protecting Cloud Environments
* Understand the cloud provider's security practices and responsibilities.
* Use strong access controls and multi-factor authentication.
* Encrypt stored and transmitted data.
* Keep systems and applications updated.
* Monitor logs and administrative activity.
* Maintain physical security at data centers.
* Perform regular backups, even when using cloud services.