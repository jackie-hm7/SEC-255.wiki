# Lecture (Mod 4)

# Module 4 – Software Security

## Vocab

* Software Security: Protecting software, applications, and the information they use or access.
* SQL: Structured Query Language, a common language used for databases.
* SQL Injection: An attack that uses input to interact with a database in unintended ways.
* Command Injection: An attack where unsanitized user input enters the system shell along with a legitimate command.
* Buffer Overflow: Occurs when an application writes more data into a memory location than it can hold.
* XSS (Cross-Site Scripting): An attack where a script is embedded into an input field and can later execute in another user's browser.
* Cookies: Small files stored by websites to maintain settings, preferences, sessions, and authentication.
* Digital Certificate: Used to help ensure that the site being connected to is legitimate.
* TLS: Used to protect data so it is not readable by people who should not see it.

## Notes

### Why Software Security Matters

* Software and web applications are being used more widely.
* IoT devices are becoming more common.
* Many systems are not using the best or most updated security practices.
* Software security is especially important when software handles sensitive information.

### Software Security Countermeasures

* Completeness of inputs → nothing important is missing.
* Correctness of inputs → data is valid and safe.
* Data in transmission → data isn't lost or altered.
* Data in storage → data remains accurate and unaltered.
* Correctness of updates → updates apply the correct values.
* Completeness of updates → all required updates occur.
* Completeness in processing → all required steps are performed.
* Correctness in processing → steps are performed correctly.

### Common Web Application Vulnerabilities

* Misconfiguration
* Invalid inputs
* Not patching known vulnerabilities
* Permissions
* Downloads
* Login/logout issues

### Web Browser Vulnerabilities

* Bad configurations
* Unnecessary or untrusted add-ons/extensions
* Pop-ups
* Scripts
* Malware/executables

### Web Server Vulnerabilities

* Default users/permissions not changed
* Sample files/scripts not deleted
* Default configurations not changed
* Bad directory permissions
* No patches
* No firewall configurations

### SQL Injection

SQL injection can be used to:

* Understand database structure and contents
* Get data from a database
* Add, modify, or delete data
* Bypass authentication
* Execute commands remotely

Most web apps have some type of data-entry form connected to a database, which creates opportunities for SQL injection.

### Command Injection

* Happens when an input isn't sanitized and enters the system shell.
* The injected input can be executed along with a legitimate command.

### Buffer Overflow

* Programs store inputs and other information in memory.
* A buffer overflow happens when more data is written to a memory location than it can hold.
* The extra data can overlap into adjacent memory space.

### XSS

* Happens when inputs aren't properly validated.
* An attacker can embed a script into an input field.
* The script can be stored by the server and passed to another user.
* The script can then execute in that user's browser.

### Cookies

Cookies can maintain:

* Settings/preferences
* Session information
* Authentication

web applications would be more secure without JavaScript and cookies, but they are useful for web functionality.

### Prevention

* Validate all inputs.
* Check things such as memory bounds and acceptable values.
* Configure web applications appropriately.
* Patch everything, including web servers, application servers, database servers, and browsers.
* Don't save credentials in a web browser.
* Log off after finishing with a web application.

### Authentication + Encryption

* Digital certificates can help verify that a website is legitimate.
* TLS helps protect transmitted data from being readable by unauthorized people.

# Lecture (Chapter 7)

# Chapter 7 – Malicious Software and Anti-Virus Software

## Vocab

* Malware: Malicious software intended to harm or damage systems or people.
* Spyware: Software that secretly monitors user activities and collects information.
* Adware: Software that displays advertisements and may track user behavior.
* Trojan: Malicious code hidden inside a seemingly legitimate program or file.
* Virus: Malware that attaches to another file and replicates when the carrier is executed.
* Worm: Self-replicating malware that can spread on its own without a carrier.
* Backdoor: Malware that provides an attacker with access to a system at a later time.
* Botnet: A network of compromised systems controlled by attackers.
* Rootkit: Malware designed to hide its own presence and other malicious activities.
* Covert Channel: A communication channel that is available through technology but is misused for unauthorized purposes.
* Session Hijacking: Taking control of an existing user session.
* Anti-Virus Software: Software used to detect, prevent, and remove malware.

## Notes

### Malware

* Malware is created to cause harm, steal information, compromise systems, or provide attackers with access.
* Malware includes spyware, adware, Trojans, backdoors, viruses, worms, and botnets.
* Common causes of infection include pirated software, untrusted downloads, malicious links, email attachments, and unpatched software.
* Weak passwords, poor configuration, and unsafe user behavior can increase the risk of infection.
* Malware can corrupt or delete files, steal personal or financial information, and use a compromised system to attack others.

### Spyware

* Spyware secretly monitors user activity and sends collected information to attackers.
* It can collect user IDs, passwords, bank information, PINs, and personal information.
* Keyloggers record what users type.
* Spyware can come through cookies, browser add-ons, or modified legitimate software.
* Protection includes trusted downloads, strong passwords, appropriate browser settings, regular updates, and Anti-Virus software.

### Trojans and Backdoors

* Trojans contain malicious code inside programs that appear useful or legitimate.
* A Trojan may perform its intended function while also performing malicious activities in the background.
* Trojans can steal information, delete files, disable security software, create backdoors, or add a system to a botnet.
* Backdoors provide attackers with access to a system at a later time.
* Trojans can be triggered by user activity, events, specific times, or remote commands.
* Common entry points include free software, email attachments, malicious websites, file sharing, and untrusted downloads.

### Rootkits

* Rootkits are designed to hide themselves and other malicious software from the user.
* They can gather information, provide attacker access, and hide malicious activities.
* Types include firmware, kernel-level, hypervisor-level, boot loader-level, library-level, and application-level rootkits.
* Rootkits are difficult to detect because they operate in stealth mode.
* Protection includes restricting administrative permissions, keeping systems patched, using Anti-Virus/rootkit protection, and regularly checking file integrity.

### Viruses and Worms

* Viruses attach themselves to carrier files and spread when the carrier is executed.
* Worms do not require a carrier and can replicate and spread through networks on their own.
* Both viruses and worms can carry Trojan code and cause significant damage.
* Virus types include boot sector, macro, file, encryption, multipartite, stealth, cluster, polymorphic, metamorphic, and sparse infecting viruses.
* Transient viruses transfer control to themselves and modify their carrier.
* TSR viruses remain in memory after the original program terminates.
* Unusual system activity can indicate a possible infection, but it is not conclusive proof.

### Botnets

* Botnets are networks of compromised systems controlled through Command & Control (C&C) servers.
* They can contain thousands or millions of infected systems.
* Botnets can be used for DDoS attacks, stealing information, and other malicious activities.
* IoT devices can also become part of botnets.
* Keeping systems protected and minimizing vulnerabilities can reduce the chance of becoming part of a botnet.

### Anti-Virus Software

* Anti-Virus software helps protect against and remove malware.
* It can protect against viruses, worms, Trojans, rootkits, spyware, phishing, malicious links, and other threats.
* Expected features include scanning files and emails, automatically detecting USB devices, cleaning or quarantining infected files, and registry protection.
* Anti-Virus software should be regularly updated and used for regular scans.
* Users should investigate Anti-Virus warnings instead of automatically ignoring them.
* Operating systems and applications should also be kept patched.
* Users should remain cautious with unfamiliar links, websites, downloads, and third-party applications.
* Anti-Virus software is not fool-proof, so users still need to maintain awareness and safe practices.

### Chapter Summary

* Malware can damage systems, steal information, or give attackers control.
* Viruses require a carrier, while worms can spread independently.
* Trojans disguise malicious code inside seemingly useful programs.
* Rootkits hide malicious activity, while botnets allow attackers to control groups of compromised systems.
* Anti-Virus software provides important protection, but it must be updated and used correctly.