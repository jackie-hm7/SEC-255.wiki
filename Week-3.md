# Lecture (Mod 3)

# Module 3 – Access Controls

## Vocab

* Access Control (AC): Controls access to computers, data, and networks.
* DAC: Discretionary Access Control, access for specific individuals.
* MAC: Mandatory Access Control, access determined by required rules.
* RBAC: Role Based Access Control, access based on a person's job/role.
* ABAC: Attribute Based Access Control, access based on attributes/conditions.
* ACL (Access Control List): Determines which users/processes are allowed access.
* AAA: Authentication, Authorization, Accounting
* IDAM (Identity and Access Management): Processes, technologies, and policies for managing digital identities and authentication/authorization.

## Notes

### What Access Control Protects Against

* Unauthorized access to information
* Unauthorized modification
* Unauthorized destruction

Basically, any type of access to information needs to be protected.

### Three Main Areas of Access Control

* Network Access → access to the network
* System Access → servers, printers, and other shared devices
* Data Access → files, documents, databases

All should be **restricted, protected, and monitored**.

### Access Control Layers

* Administrative controls → policies/procedures
* Technical controls
* Physical controls

### Administrative Controls

* Policies and procedures drive access control.
* Roles and responsibilities need to be clearly defined.
* Separation of duties is necessary.
* Access rights can be different for individuals or groups.

### Access Rights

Different users may have different permissions:

* Read-only
* Modify/change
* Create files
* Delete files

### Technical Controls

Examples:

* Passwords
* Smart cards
* Encryption
* Routers/switches/cables
* Operating systems
* Applications and services
* Data

### Physical Controls

Examples:

* Network segregation
* Electric fences
* CCTV
* Intrusion detection sensors
* Security guards
* Badges/IDs
* Biometrics

### ACL

An Access Control List specifies who/what is allowed access.

File system permissions are an example of an ACL:

* Read
* Write
* Modify
* Execute

### Network ACL

* Usually configured on routers or switches.
* Checks network packets when they arrive.
* Filters unwanted traffic.
* Can simply permit or deny hosts.
* Less sophisticated than a firewall.

### AAA

* Authentication Verifies users.
* Authorization Enforces policies and access.
* Accounting Measures resources users consume.

Can involve things like names, passwords, certificates, time restrictions, resource restrictions, and logged usage.

### IDAM

Identity and Access Management manages:

* Digital identities
* Authentication
* Authorization
* User access

It involves people, processes, and technology and aims to provide the correct information to the right user at the right time.

# Lecture (Chapter 6)

# Chapter 6 – Application and Web Security

## Vocab

* Application Security: Protecting software, applications, and the data they use.
* Input Validation: Checking that inputs are complete, accurate, within acceptable values, and properly formatted.
* SQL Injection: An attack that uses unvalidated input to interact with a database in unintended ways.
* Command Injection: An attack that uses input to gain access to the underlying web server's shell.
* Buffer Overflow: Occurs when an application writes more data to a memory location than it can hold.
* XSS (Cross-Site Scripting): An attack where a malicious client-side script is embedded in a web form and executed in another user's browser.
* Cookie Poisoning: An attack where an attacker steals or modifies a cookie to carry out unauthorized actions.
* Session Hijacking: Taking over a user's existing session.
* SSL: Secure Socket Layer, used to secure communication between a web server and browser.
* Digital Certificate: Used to authenticate a web server as legitimate.
* TLS: Transport Layer Security, an improvement of SSL.
* Least Privilege: Giving users, processes, or applications only the privileges they actually need.

## Notes

### Common Application Vulnerabilities

* Misconfiguration
* Unvalidated inputs
* Coding defects/errors
* Man-in-the-middle attacks
* Man-in-the-browser attacks
* Session hijacking
* Weak encryption keys
* Weak/default passwords
* Weak authentication
* SQL injection
* Buffer overflows

### Eight Characteristics of Application Security

* Completeness of inputs
* Correctness of inputs
* Completeness of processing
* Correctness of processing
* Completeness of updates
* Correctness of updates
* Integrity of data in storage
* Integrity of data in transmission

### Completeness vs. Correctness

* Completeness → making sure all required information or processing is present.
* Correctness → making sure the information or processing is accurate.
* Incomplete inputs or processing can cause transactions to fail or only partially complete.
* Incorrect inputs or processing can cause inaccurate or unreliable results.
* Critical applications should check both completeness and correctness.

### Data in Storage

* Data should not be directly modified without authorized application controls.
* Unauthorized changes to stored data can affect the integrity and credibility of the application.
* Protection can include:
  * Record/database checksums
  * Strong logging
  * Regular integrity checks
  * Restricting modifications to normal application interfaces

### Data in Transmission

* Data transmitted between systems can be exposed to attacks.
* Man-in-the-middle and man-in-the-browser attacks can modify transmitted data.
* Critical data should be securely transmitted using encryption.

## Application Design and Development

* Security should be considered throughout the entire application design and development life cycle.
* Requirements gathering and architecture/design should include security and integrity requirements.
* Risk assessment should be performed during each phase.
* Risk controls can be built into the application or into procedures.
* Secure coding standards should be followed.
* Third-party tools, operating systems, databases, and other underlying platforms can also introduce security issues.
* Testing should include:
  * Unit Testing
  * System Testing
  * Integrated Testing
  * Regression Testing
* Testing should check both what the application should do and what it should not do.

### Secure Development Guidelines

* Understand and document security requirements.
* Include security requirements in architecture and design.
* Follow secure coding standards.
* Validate inputs, including boundaries, allowed values, and format.
* Use strong login mechanisms.
* Encrypt sensitive data during transmission.
* Use the Least Privilege Principle.
* Handle errors and exceptions appropriately.
* Configure all settings appropriately.
* Use vetted algorithms.
* Use counter checks for critical processing.
* Remove unwanted or unused functions.
* Have proper logout mechanisms.
* Use secure protocols.
* Maintain logging and auditing.
* Use strong configuration management.
* Perform strong testing.
* Maintain strong control over software releases.

## Web Applications

A typical web application has three main parts:

* Client tier → web browser
* Business layer → application server
* Data layer → database/server

Web servers host websites and serve requested web pages. HTTP and HTTPS are commonly used for communication.

### Web Browser Vulnerabilities

* Inappropriate configuration
* Unnecessary or untrusted add-ons
* Malware or executables
* Not applying security updates

Browser settings of concern include:

* Security settings
* Privacy settings
* Allowed protocols
* Pop-up settings
* Cookies
* Scripts

### Browser Protection

* Configure the browser appropriately.
* Keep the browser updated.
* Disable or remove unnecessary/untrusted add-ons.
* Pay attention to certificate warnings.
* Configure the operating system properly.
* Use a reputable antivirus program.

## Web Server Vulnerabilities

Common problems include:

* Default users and permissions not changed
* Sample files/scripts not removed
* Default configuration not changed
* Incorrect file/directory permissions
* Unpatched security defects

Other possible attacks include:

* DNS attacks
* URL poisoning
* Man-in-the-middle attacks
* Password cracking
* Cookie poisoning
* Buffer overflows
* SQL injection

### Web Server Protection

* Change or disable default users and settings.
* Regularly patch the web server and operating system.
* Remove unnecessary sample files and scripts.
* Set file and directory permissions appropriately.
* Use Least Privilege.
* Use strong passwords.
* Only keep necessary ports and services active.
* Encrypt traffic when necessary.
* Keep data files off the web server.
* Monitor logs.
* Disable tracing and debugging when not needed.
* Check certificate validity.
* Use separate physical servers for different services when possible.
* Do not allow local logins on the web server.
* Validate server-side session IDs.
* Regularly scan for vulnerabilities.
* Perform input validation and boundary checks.

## Web Application Vulnerabilities

Common vulnerabilities include:

* SQL Injection
* Command Injection
* Buffer Overflow
* Cross-Site Scripting
* Cookie Poisoning
* Session Hijacking

Many of these attacks happen because user inputs are not properly validated.

### SQL Injection

* Happens when web application inputs are used to create SQL queries without proper validation.
* Can occur through login pages or other web forms.
* Can potentially bypass authentication.
* Can allow attackers to:
  * Understand database structure
  * Get data from databases
  * Add, modify, or delete data
  * Bypass authentication
  * Execute commands remotely
* Error messages should be customized so they do not reveal unnecessary information.

### Command Injection

* Uses specially created input to gain shell access to the underlying web server.
* Can inject additional commands into the system.
* Can also inject code into system files or execute scripts.

### Buffer Overflow

* Happens when an application writes more data to memory than the location can hold.
* Usually caused by missing bounds checks or input validation.
* Extra data can overwrite adjacent memory.
* Can:
  * Alter program execution
  * Control program execution
  * Modify internal variables
  * Cause incorrect outputs
  * Cause programs or systems to shut down
* Two types:
  * Stack Based Buffer Overflow
  * Heap Based Buffer Overflow

### Cross-Site Scripting

* Usually happens when inputs are not validated.
* An attacker embeds a client-side script into a web form.
* The server stores the script and sends it to another user.
* The script then executes in the other user's browser.
* Can redirect users to malicious servers, exploit user privileges, or steal session information.

### Cookie Poisoning

* Can happen through Cross-Site Scripting or phishing.
* An attacker can steal a user's cookie.
* The attacker can modify the cookie and use it to carry out unauthorized actions.

### Session Hijacking

* Involves taking over an existing user session.
* Session Sidejacking → attacker tracks traffic and takes over a session.
* Session Prediction → attacker studies session IDs and attempts to predict valid ones.
* Session Fixation → attacker gets a session ID and causes the victim to use that same session.
* Session information can also be stolen through cookies or malicious scripts.

## Preventing Web Application Vulnerabilities

* Validate all inputs.
* Check input format, boundaries, and acceptable values.
* Configure web applications appropriately.
* Regularly patch web, application, and database servers.
* Do not save login credentials in the browser.
* Do not save unnecessary information in the browser.
* Log out when finished.
* Use strong encryption where needed.
* Do not store encryption keys on the web server.
* Define appropriate access rights.
* Use proper logout mechanisms.
* Check that certificates are valid and have not expired.
* Manage cookies properly.
* Regularly perform vulnerability scans and penetration testing.

## SSL and Digital Certificates

* SSL secures communication between a web server and client browser.
* SSL uses public key encryption to exchange symmetric encryption keys.
* The symmetric key is then used to encrypt communication.
* Digital certificates authenticate the web server.
* Certificates are issued by trusted certificate authorities.
* SSL provides confidentiality and helps protect the integrity of transmitted data.

### SSL Process

1. Browser requests the web server's digital certificate.
2. Web server provides the certificate.
3. Browser checks the certificate and the server's public key.
4. The web server proves it has the corresponding private key.
5. Browser sends its request using the shared symmetric key.
6. Web server responds using the shared symmetric key.

### Certificate Warnings

A browser may warn when:

* The certificate is invalid or expired.
* The certificate is not signed by a recognized certificate authority.
* The name on the certificate does not match the server's domain.

TLS is an improvement of SSL.


## Access Control Lab (Part 1)
### Deliverable 1: 
#### Enter and see if you get their page. 
##### (Take a Snip of a successful connection)
<img width="503" height="114" alt="Screenshot 2026-09-09 at 11 07 45 AM" src="https://github.com/user-attachments/assets/18d8cc27-a5f3-41f2-8e5e-4a988b7ca6e5" />

### Deliverable 2: 
#### Attempt to connect to a neighbor’s website page again. This time, the port 80 rule should block it.  
##### (Take a Snip of an unsuccessful connection)
<img width="630" height="420" alt="Screenshot 2026-09-07 at 6 46 19 PM" src="https://github.com/user-attachments/assets/62b27222-374c-4c6e-9a32-660fb6bc23ad" />

### Deliverable 3: 
#### Show the instructor:
##### Take a snip of the result when Neighbor 1 edits (or attempts to edit) the file.
<img width="282" height="81" alt="Screenshot 2026-09-13 at 9 08 01 AM" src="https://github.com/user-attachments/assets/ff65f4a3-194a-4b82-8f06-8fb59f3d3011" />

##### Take a snip of the result when Neighbor 2 edits (or attempts to edit) the file. 
I ran out of time for this, I was attending the meeting from my grandmothers house and then had to go home before we finished. I then didn’t have tme to catch up in our meeting for access control 2 because I had to go right after we finished.


### Deliverable 4: 
#### Answer the following questions based on your experience in this lab:
##### Why is it important to have multiple layers of access instead of relying on just one? Give a specific example from the lab.
Because maybe you want to give people some access but not full control. An example of this from lab is giving my groupmates remote access to my VM, but only one of them got read/write access to the folder and the other got read only. In addition, maybe if I had a 3rd groupmate they wouldn’t have had any access to the folder at all, but still access to my VM remotely for other purposes. If there was only one later then either all users would have no access to my VM, or full access.

##### When you blocked your neighbor's web access with the firewall, it was very secure… but they couldn't access your website at all. In a real business, you need to balance security with legitimate access. Describe one scenario where you might need to allow access through a firewall while still maintaining security.
A business with a webpage that has their legal documentation and documentation of all of their actions as a business isn’t something the public needs to see, so a firewall should eb in place, but the legal team at that company would still need access, so that would be an appropriate scenario to allow some access through a firewall.

##### Imagine you accidentally gave a user "Full Control" permissions instead of "Read Only" on a folder containing sensitive company financial data. What could go wrong? What would be the potential consequences?
They could potentially edit it ina way that benefits them, or alternatively just delete all the data, intentionally or not. That would result in potentially severe financial and/or legal consequences for the company. 

##### You created user accounts with "simple passwords for sharing purposes" in this lab. Why would this be a terrible idea in a real production environment? What should you do instead?
Anyone could guess those passwords and potentially have read or read/write access to my folder, and remote access to my VM in general. Instead I would create complex passwords for them, using capital letters, normal letters, numbers, and symbols. It would be at least 10 characters long, and when I’m telling them their passwords I would tell them in person or give them a sticky note if possible. (because in this lab I just messaged them their passwords on google chat, which is not a secure way to share that kind of information)

##### Think about a website or online service you use regularly. Identify at least TWO types of access control that service probably uses to protect your data. Be specific.
I use google drive every day (not directly, but I use google services like google docs and google keep which are directly linked to google drive) It uses file-level access control by allowing the owner to choose who can view, comment on, or edit any given file. It also uses authentication by making sure that users are logged into the right account before being able to view something. (the reason you can’t open a google doc after chrome updates and it signs you out without re-entering your password)

## Access Control Lab (Part 2)
### Deliverable 1: 
#### Answer the following questions
##### What does "Inbound connections" show for each profile (Domain, Private, Public)? What is the default behavior… block or allow?
Domain, Private, & public: Inbound connects that’d don’t match a rule are blocked
##### Why might this default make sense from a security perspective?
An outbound connecton is far less likely to cause harm than an inbound connect, because an inbound connection is what it sounds like, something coming in. It’s far more important that everything about what is coming into a system is following all rules than something leaving the system.

### Deliverable 2:
#### Take a screenshot showing your custom firewall rules list
<img width="613" height="93" alt="Screenshot 2026-09-12 at 3 35 44 PM" src="https://github.com/user-attachments/assets/1abe0ffa-b336-4e9e-91ac-2b94e52ad8be" />

### Deliverable 3: 
#### Take a screenshot of a failed RDP session for your neighbors.
<img width="607" height="338" alt="Screenshot 2026-09-12 at 3 41 27 PM" src="https://github.com/user-attachments/assets/35409449-666d-41e7-8872-61fe48c6f652" />

### Deliverable 4: 
#### Take a screenshot of a failed ping from the blocked IP address.
<img width="424" height="234" alt="Screenshot 2026-09-12 at 3 45 24 PM" src="https://github.com/user-attachments/assets/e94198de-2134-4d00-a2ec-0a670c0ef9b6" />

### Deliverable 5: 
#### Create an Attack Timeline (well, what would be an attack timeline if we had been attacked…). Fill in entries for:
##### All web access attempts (successful and blocked)
##### All RDP attempts (successful and failed)
<img width="549" height="209" alt="Screenshot 2026-09-13 at 5 31 56 PM" src="https://github.com/user-attachments/assets/5d9a1135-f3ee-4a6d-a042-879f480267c3" />


### Deliverable 6: 
#### Answer these analysis questions
##### What activity shows up in IIS logs but NOT in Event Viewer?
Activity on /web1.html.
##### What activity shows up in Event Viewer but NOT in IIS logs?
Remote connections/attempts to remotely connect to a computer.
##### Which neighbor's blocked web attempts appear in your logs? Why?
Gavin’s because he was accessing my /web1.html
##### If you saw 50 Event ID 4625 entries in 2 minutes, what would that indicate?
Someone is trying (and failing) to remotely access my computer because they don’t have the right password.
##### How many failed login attempts before you'd investigate?
One failed login would be all it took for me to investigate (at least in my own use case) because there is absolutely nobody that should have access to my PC.
