# Lecture (Mod 2)

## Vocab

* Information Security (InfoSec): Protecting sensitive information from unauthorized access, use, disclosure, modification, destruction, or disruption.
* CIA Triad: Confidentiality, Integrity, Availability
* Authentication: Confirming that the right people, services, or applications can access resources.
* Authorization: Permission granted to access a system resource.
* Access Control: Managing who is authorized to access data/resources.
* IDS: Monitors for malicious/suspicious activity or security policy violations.
* IPS: Identifies malicious traffic and blocks it.
* Server Hardening: Reducing a server's attack surface.
* Defense in Depth: Using multiple integrated layers of security.
* Risk Assessment: Evaluating risks, vulnerabilities, threats, existing controls, and overall risk exposure.
* Gap Analysis: Finding vulnerabilities/gaps and checking whether security protections still work after changes.
* Business Impact Analysis (BIA)**: Identifies critical business activities and how long they can be unavailable.

## Notes

### Security Layers

* Communications
* Physical
* Software
* People

Effective security needs to consider **all layers**. This is **Defense in Depth**.

### CIA

* **Confidentiality** → information isn't disclosed to unintended sources
* **Integrity** → information stays accurate and isn't improperly modified
* **Availability** → information is accessible when needed

### People, Procedures, Technology

All three need to be supported and enforced for security to be effective.

### Policies vs. Procedures

* **Policies** establish what the organization intends to do.
* **Procedures/processes** describe how the policies are implemented.

### Risk Assessment

Should consider:

* The organization as a whole
* Information assets
* Threats and vulnerabilities
* Existing controls
* Overall risk exposure

Should be done **methodically**, not ad hoc.

### Implementation / Operations

Security should be implemented in an **integrated, organization-wide** way rather than in isolated silos.

Day-to-day operations should follow established policies and procedures. Bypassing them for convenience can create security problems.

### Monitoring

* Used to detect and respond to threats.
* Firewalls and IDS/IPS can help monitor activity.
* Log analysis can help determine causes and improve defenses.

### Compliance & Auditing

* Policies and procedures need to be checked periodically.
* Organizations change, so policies can become outdated.
* Employees need to be trained on policies and procedures.
* Audits can be internal or external.

### Crisis Management

Organizations need plans for things like:

* Natural disasters
* Employee/management mistakes
* External attacks

Plans should identify responsibilities and be **tested** to make sure they actually work.

## Frameworks Mentioned

* ISO/IEC 27001
* NIST SP 800-39
* NIST SP 800-53
* SABSA

Different frameworks may use different layers, but they have core layering concepts in common.

# Chapter 4 – Access Controls

## Vocab

* Access Control: A security feature that controls access to systems and resources.
* Authentication: Verifying the identity of a user or host.
* Authorization: Determining what a user is allowed to access based on their role.
* DAC: Discretionary Access Control, access is based on the resource owner's decision.
* MAC: Mandatory Access Control, access is based on security clearance and information classification.
* RBAC: Role Based Access Control, access is based on a person's role and responsibilities.
* ABAC: Attribute Based Access Control, access is based on multiple attributes and conditions.
* ACL: Access Control List, rules that allow or deny access to resources.
* AAA: Authentication, Authorization, and Accounting.
* RADIUS: Protocol used for centralized AAA for network access.
* TACACS+: Authentication protocol that separates authentication and authorization.
* LDAP: Lightweight Directory Access Protocol, used as a central directory for user authentication and authorization.
* Active Directory: Microsoft service that provides centralized authentication and authorization.
* IDAM: Identity and Access Management, processes, technologies, and policies for managing digital identities and access.
* SSO: Single Sign-On, allows a user to authenticate once and access multiple applications.

## Notes

### What Access Control Protects Against

* Unauthorized access to information
* Unauthorized modification of information
* Unauthorized destruction of information

Access can be physical or logical, so both need to be restricted and protected.

### Authentication and Authorization

* Authentication → verifies who a user is.
* Authorization → determines what the user is allowed to access.
* Authentication comes before authorization.
* Username and password are common authentication methods.
* Authentication can also use things such as smartcards, fingerprints, digital signatures, and certificates.

### Confidentiality and Data Integrity

* Different information has different levels of sensitivity.
* Access controls help make sure only appropriate users can access sensitive information.
* Data integrity means information is correct, complete, and protected from unauthorized changes.
* Data integrity can be protected with:
  * Checksums
  * File integrity software
  * Encryption
* Logs can be used to monitor access and investigate unauthorized activity.

### Three Types of Access

* Network Access → access to network resources.
* System Access → access to servers, printers, and other shared devices.
* Data Access → access to files, documents, and databases.

All three should be **restricted, protected, and monitored**.

### Need-to-Know and Need-to-Do

* Users should only receive the access they need for their job.
* Different users can have different access levels.
* Internal users may have full access while external users or contractors may have read-only access.
* Resources can have classifications such as confidential, private, public, or internal use only.
* Access should be based on roles, responsibilities, and job functions.

## Access Control Layers

### Administrative Controls

* Based on policies and processes.
* Define roles and responsibilities.
* Include segregation of duties.
* Access Control Policies define how an organization handles access.

### Segregation of Duties

* Important responsibilities should be divided between different people.
* Helps prevent fraud and violations of organizational policies.

### Technical Controls

* Implemented through technology.
* Examples:
  * Passwords
  * Smartcards
  * Encryption
  * Network access controls
  * System access controls

### Physical Controls

* Protect physical access to systems and information.
* Examples:
  * Security guards
  * Badges
  * Biometric controls
  * CCTV
  * Physical network segregation
  * Perimeter security

## Technical Access Controls

### Passwords

* Passwords can be static or dynamic.
* Static passwords stay the same for each login.
* Dynamic passwords are generated each time they are needed.
* Weak passwords can be guessed or cracked.

### Smartcards

* Add another layer of security to passwords.
* Can use technologies such as RFID or chip-based cards.

### Encryption

* Protects confidentiality and integrity.
* Requires a key to decipher the information.
* Can protect both stored and transmitted information.

### Network Access

* Network devices should have default passwords changed.
* Strong authentication should be used.
* Unwanted or unused ports should be closed.
* Network equipment should only establish connections with authentic or valid systems.

### System Access

* Access to operating systems and applications should follow need-to-know and need-to-do principles.
* Giving every user administrative privileges should be avoided.
* Applications should not give users unlimited access.

## Access Control Models

### DAC

* The resource owner decides who gets access and what they can access.
* Uses a need-to-know model.
* ACLs are an example of DAC.

### MAC

* Access is based on security clearance and information classification.
* Higher clearance can access lower-level information, but lower clearance cannot access higher-level information.
* Still uses need-to-know or need-to-use.
* Often used in government organizations.

### RBAC

* Access is based on a person's role and responsibilities.
* Users receive access based on what they need to do for their job.
* Different roles can have different read, write, or modify permissions.
* The chapter says RBAC works well for companies with high employee turnover.

### ABAC

* Access is based on multiple attributes.
* Attributes can include:
  * User identity or role
  * Device
  * File or database
  * Location
  * Time
* Policies determine what operations are allowed and under what conditions.
* ABAC can dynamically make access decisions.
* It is more complex to implement but can provide more detailed access control.

## Access Control Lists

### File System ACLs

Files have three basic rights:

* Read → view the contents of a file.
* Write → modify the file.
* Execute → run a program or script.

Access can be assigned to individual users or groups.

### Network ACLs

* Filter network traffic.
* Can permit or deny traffic.
* Usually configured on routers or switches.
* Rules can use source IP, destination IP, and traffic type.
* Packets are checked against the ACL rules and then permitted or denied.

## AAA Framework

* Authentication → identifies and verifies the user.
* Authorization → determines what the user is allowed to do.
* Accounting → records resource usage and activity for auditing, billing, or cost allocation.

AAA can collect information such as:

* User identities
* Data transmitted and received
* Commands executed
* Start and end times

Protocols used with AAA include RADIUS, TACACS+, and Kerberos.

## RADIUS and TACACS+

* RADIUS provides centralized AAA for network access.
* A central RADIUS server maintains user profiles and access information.
* TACACS+ is an authentication protocol commonly used for remote network access.
* RADIUS uses UDP.
* TACACS+ uses TCP.
* RADIUS combines authentication and authorization in a user profile.
* TACACS+ separates authentication and authorization.

## LDAP and Active Directory

### LDAP

* Used as a central directory for user authentication and authorization.
* Can store information about users and their roles.
* Uses a client/server model.
* Allows organizations to manage users through one central directory.

### Active Directory

* Microsoft service that provides authentication and authorization.
* Stores information about users, systems, resources, and groups.
* Objects are managed centrally and organized into organizational units.
* Uses Group Policy settings.

## IDAM

* Identity and Access Management manages digital identities and access.
* Helps protect resources from unauthorized access.
* Goal: provide the right user with the right information at the right time.
* Includes:
  * Authentication
  * Authorization
  * User management
  * Data management
* Technologies related to IDAM include Active Directory, SSO, password managers, STS, OAuth, and RBAC.

### Single Sign-On

* SSO allows a user to enter their credentials once and access multiple applications.
* The user does not have to repeatedly enter their login information during the session.


# Week 2 Assignment
## Answer the following:

1. A common method of categorizing security issues is the CIA triad: Confidentiality, Integrity, and Availability. Which of these are affected if someone knows your campus login and password? Describe the risk.

If someone knows my campus login and password, all three parts of the CIA triad could be affected. Confidentiality would definitely be affected because they could access private information, like my grades and emails. Integrity might also be affected because they could totally change information, write emails, or submit work that looks like it's coming from me. Finally, availability also may be affected because they could potentially change my password or do something else to stop me from getting into my account. The risk of all that is what I already stated, but to summarize, an attacker could gain unauthorized access to my account and view, change, or interfere with all my personal and school information.

2. Do you think security cameras are a positive move or negative? Explain: Do some research and cite some examples of uses of security cameras in good or bad ways. 

I think that whether security cameras have a positive or negative impact relies heavily on how and why they are implemented into a given situation. I believe the use of security cameras as a means of keeping watch over something for the sake of keeping it secure is reasonable, and it's what they were designed to be for, but I don't think the use of them as surveillance of the public is acceptable in any way, shape, or form (#deflockamerica). When implemented correctly (or in the ways that I view as "correct") security cameras are extremely useful. Without the cameras, keeping watch over something like a back door to an office building would require an actual human guard there 24/7, which is not only a difficult job to find people willing to do, but it's also filled with problems, like if the guard misremembered what he saw or was knocked unconscious. That's not to say security cameras are invincible, but a well-hidden one is far better than having a person keeping watch all the time. 
