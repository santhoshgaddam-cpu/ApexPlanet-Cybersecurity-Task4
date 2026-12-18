# PENETRATION TESTING REPORT
## ApexPlanet Cybersecurity Internship – Task 4
### Exploitation & System Security

---

## 1. Introduction

Penetration testing is a security assessment process used to identify, analyze, and understand security vulnerabilities in computer systems, networks, and applications.

This report documents the practical activities performed as part of Task 4 – Exploitation & System Security during the ApexPlanet Cybersecurity Internship.

The assessment focuses on understanding penetration testing methodology, controlled vulnerability exploitation, password security, social engineering awareness, malware analysis fundamentals, and system hardening.

All practical activities are intended for an authorized and isolated virtual lab environment.

## 2. Objectives

- Understand the penetration testing methodology.
- Identify and study vulnerabilities in an intentionally vulnerable lab machine.
- Understand exploitation using the Metasploit Framework.
- Learn password auditing and hash analysis.
- Understand social engineering through safe simulations.
- Study static and dynamic malware analysis.
- Apply basic Linux system hardening techniques.
- Document observations, evidence, and security recommendations.

## 3. Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Virtualization | VMware Workstation |
| Network Type | Host-Only / Isolated |
| Kali IP Address | 192.168.159.128 |
| Target IP Address | 192.168.159.129 |

**Scope:** Testing is restricted to the intentionally vulnerable Metasploitable 2 virtual machine and the designated Kali Linux lab environment.

**Limitation:** No external, public, or production systems are included in this assessment.

## 4. Penetration Testing Methodology

The assessment follows these general phases:

1. Reconnaissance – Collecting information about the target.
2. Scanning and Enumeration – Identifying accessible services and potential weaknesses.
3. Exploitation – Validating selected vulnerabilities in the authorized lab.
4. Post-Exploitation – Understanding the security impact of an established lab session.
5. Reporting – Documenting observations, evidence, risks, and recommendations.

## 5. Activity 1 – Penetration Testing Methodology

### Objective
Understand the standard phases of penetration testing and the purpose of each phase.

### Procedure
- Studied reconnaissance techniques.
- Reviewed network scanning and enumeration concepts.
- Studied controlled exploitation.
- Learned basic post-exploitation concepts.
- Reviewed the importance of documenting security findings.

### Observation
The penetration testing methodology provides a structured approach to identifying and assessing security weaknesses.

### Result
The major phases of penetration testing were studied and documented.

## 6. Activity 2 – Exploitation with Metasploit

### Objective
Understand vulnerability exploitation using the Metasploit Framework in an authorized lab environment.

### Tools
- Kali Linux
- Metasploit Framework
- Metasploitable 2

### Procedure
Document the actual steps performed:
1. Started the Kali Linux and Metasploitable 2 virtual machines.
2. Verified connectivity between the lab machines.
3. Identified relevant services and potential vulnerabilities.
4. Selected and examined an appropriate Metasploit module.
5. Performed the authorized lab exploitation test, if completed.
6. Examined the resulting session and documented observations.


### Security Recommendation
- Apply security patches.
- Remove unnecessary services.
- Use secure service configurations.
- Monitor systems for suspicious activity.

## 7. Activity 3 – Password Attacks

### Objective
Understand password weaknesses, password auditing, and password hash analysis.

### Tools
- Hydra
- John the Ripper

### Procedure
Document the authorized lab tests performed:
1. Studied password security concepts.
2. Examined the authorized test account and password-auditing setup.
3. Performed the configured password audit, if completed.
4. Studied password hash formats.
5. Used John the Ripper for authorized hash analysis, if completed.


### Security Recommendation
- Use strong and unique passwords.
- Implement account lockout and rate limiting.
- Enable multi-factor authentication.
- Store passwords using secure salted hashing algorithms.

## 8. Activity 4 – Social Engineering Awareness Simulation

### Objective
Understand social engineering risks and improve awareness of phishing attempts.

### Procedure
- Studied common social engineering techniques.
- Reviewed phishing indicators.
- Designed or examined a safe awareness simulation, if completed.
- Identified preventive measures.

### Security Recommendation
- Verify suspicious links before opening them.
- Avoid sharing credentials through unknown websites.
- Verify unexpected requests from senders.
- Conduct regular security awareness training.

## 9. Activity 5 – Malware Basics

### Objective
Understand static and dynamic malware analysis and safe sample handling.

### Procedure
- Studied static analysis concepts.
- Studied dynamic analysis concepts.
- Reviewed sandbox environments.
- Analyzed a benign sample, if completed.

### Security Recommendation
- Use isolated analysis environments.
- Avoid executing unknown files on personal systems.
- Use updated endpoint protection.
- Maintain regular backups.

## 10. Activity 6 – System Hardening

### Objective
Improve Linux system security through updates, firewall configuration, and service management.

### Tools
- Kali Linux
- UFW Firewall
- Linux Terminal

### Procedure
1. Checked operating system and kernel information.
2. Reviewed installed security updates.
3. Applied available updates after reviewing the package changes.
4. Installed and configured UFW.
5. Configured default incoming and outgoing firewall policies.
6. Reviewed running services.
7. Identified unnecessary services and disabled them only when appropriate.
8. Verified firewall status and system connectivity.


### Security Recommendation
- Install security updates regularly.
- Restrict unnecessary incoming network connections.
- Disable unused services carefully.
- Review firewall rules periodically.
- Monitor system services and network activity.


## 11. Overall Security Recommendations

1. Keep operating systems and applications updated.
2. Use strong authentication mechanisms.
3. Restrict unnecessary network services.
4. Configure firewalls with appropriate access rules.
5. Monitor network traffic and system logs.
6. Conduct regular security assessments.
7. Train users to recognize phishing and social engineering attempts.
8. Follow safe malware analysis practices.

## 12. Conclusion

Task 4 provides practical exposure to important cybersecurity concepts, including penetration testing methodology, vulnerability exploitation, password security, social engineering awareness, malware analysis, and system hardening.

The activities demonstrate why identifying vulnerabilities, validating security controls, documenting findings, and applying appropriate mitigations are important for maintaining secure systems.

All testing described in this report is restricted to the authorized educational lab environment.

## 13. Evidence and Screenshots

Attach relevant screenshots in the repository's `Screenshots/` folder.

Suggested evidence:

- System information
- Lab network connectivity
- Vulnerability scanning results
- Metasploit testing results
- Password auditing results
- Social engineering awareness simulation
- Malware analysis observations
- Firewall configuration
- Running services
- Final security verification

Only include screenshots corresponding to activities actually performed.

## 14. Internship Details

| Field | Details |
|---|---|
| Organization | ApexPlanet Software Pvt. Ltd. |
| Internship Domain | Cybersecurity / Ethical Hacking |
| Task Number | Task 4 |
| Task Title | Exploitation & System Security |
| Report Type | Penetration Testing Report |
