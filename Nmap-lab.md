# Nmap Lab

## Deliverable 1
| Options          | What's it do?                                                          |
| ---------------- | ---------------------------------------------------------------------- |
| Ping Scan        | This scan only find which targets are up and does not port scan them.  |
| Quick scan plus  | A quick scan plus OS and version detection.                            |

## Deliverable 2

(NOTE: My screenshots do not look like they’re from wireshark, they were not taken in wireshark, I exported my captures as .csv files and uploaded them to google sheets to make my life easier!)

### What is the IP?
Im not sure what to screenshot for this one, I just listed what IPs I recall inputting into zenmap as targets:
* 10.0.17.1-254
* 10.0.17.7-13
* 10.0.17.25
### What ports were open?
1. No open ports i could find

2. ports: 21, 8080, 445, 3306, 80, 22, 443, 139
<img width="1103" height="218" alt="Screenshot 2026-10-24 at 11 21 53 AM" src="https://github.com/user-attachments/assets/0db2abe0-6aaa-4fcd-a9d9-38ef7a3ba79b" />

3. port: 5555
<img width="1092" height="121" alt="Screenshot 2026-10-24 at 1 59 15 PM" src="https://github.com/user-attachments/assets/56788637-574b-4dfd-baa5-23f6577866dc" />

Source: https://hub.ivanti.com/s/article/Easy-Guide-to-Reading-Wireshark-Captures-and-Identifying-Filtered-or-Blocked-Ports?language=en_US (helped me understand what i could enter in my filter to google sheets to show me what my open ports were)

### What services were running on open ports?
1. No open ports i could find

2. 21: FTP (file transfer protocol), 8080: http proxy, 445: microsoft ds smb (server message block), 3306: MySQL, 80: http, 22: ssh (secure shell), 443: http over ssl, 139: netBIOS

3. 5555: android debug bridge

source(s): https://networkproguide.com/common-ports-cheat-sheet/, https://www.pentestpad.com/port-exploit/port-5555-android-debug-bridge-adb 

### What is the OS?
1. Lack of open ports means i cant tell by looking at my sheet but I am aware form actually doing the lab it was Linux
2/3. under info in the screenshots you can see that for every open port it says “Win:64240” - according to my research that is a fingerprint of Linux as an OS

Source: https://www.youtube.com/watch?v=PFhDUfiMTG0 (and google’s AI overview, which was where this vid was linked):
<img width="601" height="121" alt="Screenshot 2026-10-24 at 2 01 49 PM" src="https://github.com/user-attachments/assets/56f7a4e0-93de-4a0c-8f9e-b39064212d70" />

### How many filtered ports were there?

1. 0

2. 0

3. 0

### How many closed ports were there?

1. 0

2. 92

3. 999

## Deliverable 3 

### What additional information could you find out about the services the hosts were running? 

It can tell me the name of services they’re running through that port, and any plaintext went to that port will be shown

### What port number do you see, and can anyone else in the class see it? Be sure to include screenshots.

5555, anyone can see it because the port is open, so if anyone else did the same scan on the classmates IP they would get the same results.

<img width="1092" height="121" alt="Screenshot 2026-10-24 at 1 59 15 PM" src="https://github.com/user-attachments/assets/56788637-574b-4dfd-baa5-23f6577866dc" />

## Deliverable 4

### Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? What does the presence or absence of a handshake tell you about whether a port is open or closed?

No 3-way handshake. An open port starts the handshake by returning a SYN, ACK packet, showing its ready to make a full connection, a closed port stops the 3 way handshake by returning an RST, ACK packet, ending the connection

### Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using? 

Yes. port: 5555, protocol: TCP

### If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators.

A sudden flood of connection attempts targeting a bunch of different ports from a single source IP, and seeing so many outgoing SYN packets followed quickly by RST packets.

### Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?

<img width="267" height="510" alt="Screenshot 2026-10-24 at 1 35 39 PM" src="https://github.com/user-attachments/assets/76e6fc59-3a02-486f-96a8-3a004e57c22c" />

The frequency and volume of captures shows that Nmap is very loud.

## Deliverable 5

### From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?

The main risks are plaintext netcat traffic, exposed open ports, and an unsegmented local network. They can be addressed by replacing netcat with SSH, closing unused ports with a firewall, and isolating network traffic

### How does network scanning help both attackers and defenders? What does this tell you about regular security audits?

Attackers scan to find open ports and software vulnerabilities, while defenders scan to discover exposed services and fix security flaws first. This makes regular audits needed for catching misconfigurations before they're exploited.

### What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?

Quick Scan Plus checks only common TCP ports fast for routine checks, while Intense Scan Plus UDP probes all top TCP and UDP ports with OS detection for full audits. Use Quick Scan for speed and Intense Scan for complete security evaluations.

### Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?

A port shows as "filtered" when probe packets are blocked or dropped before reaching the target, so Nmap gets no response. This indicates an active firewall or network security rule filtering incoming traffic.

### Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?

Scanning generates traffic identical to an attack, which can disrupt systems or trigger security alarms if unauthorized. Unpermitted scanning leads to severe legal penalties like criminal charges, as well as expulsion (from a school or company).