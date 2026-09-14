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

# Reading
## Chapter 4


# Week 2 Assignment
## Answer the following:

1. A common method of categorizing security issues is the CIA triad: Confidentiality, Integrity, and Availability. Which of these are affected if someone knows your campus login and password? Describe the risk.

If someone knows my campus login and password, all three parts of the CIA triad could be affected. Confidentiality would definitely be affected because they could access private information, like my grades and emails. Integrity might also be affected because they could totally change information, write emails, or submit work that looks like it's coming from me. Finally, availability also may be affected because they could potentially change my password or do something else to stop me from getting into my account. The risk of all that is what I already stated, but to summarize, an attacker could gain unauthorized access to my account and view, change, or interfere with all my personal and school information.

2. Do you think security cameras are a positive move or negative? Explain: Do some research and cite some examples of uses of security cameras in good or bad ways. 

I think that whether security cameras have a positive or negative impact relies heavily on how and why they are implemented into a given situation. I believe the use of security cameras as a means of keeping watch over something for the sake of keeping it secure is reasonable, and it's what they were designed to be for, but I don't think the use of them as surveillance of the public is acceptable in any way, shape, or form (#deflockamerica). When implemented correctly (or in the ways that I view as "correct") security cameras are extremely useful. Without the cameras, keeping watch over something like a back door to an office building would require an actual human guard there 24/7, which is not only a difficult job to find people willing to do, but it's also filled with problems, like if the guard misremembered what he saw or was knocked unconscious. That's not to say security cameras are invincible, but a well-hidden one is far better than having a person keeping watch all the time. 
