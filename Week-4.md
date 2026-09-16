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

