10:
Network Security Goals & Attack Types
The CIA Triad: The fundamental goals of network security are protecting Confidentiality, maintaining Integrity, and ensuring Availability of all information assets.

Classification of Network Attacks:

Network Access Attacks: Intruders attempt unauthorized access by cracking credentials, exploiting misconfigurations, or abusing existing low-level network access.

Denial of Service (DoS / DDoS): Attacks targeting system availability by flooding resources to bring networks down; distributed attacks span multiple geographical systems.

Reconnaissance Attacks: Scanning network devices, open TCP ports, and operating system fingerprints to map vulnerabilities for future attacks.

The Insider Threat: The greatest risk often comes from insiders who already possess network knowledge and access privileges, making combined insider/outsider attacks exceptionally dangerous.

2. Evolution of Network Architecture
Closed vs. Open Networks:

Closed Networks: Early enterprise networks with zero external connectivity or World Wide Web access, built purely for trusted local parties.

Open Networks: Modern architectures required to support e-commerce, cloud computing, supply chain management, web applications, and mobile workforces/telecommuters.

Three-Layer Network Model: Networks are structured across the Access Layer, Distribution Layer, and Core Layer, requiring security measures at every tier.

3. Firewall Core Functions & Inspection Types
Basic Definition: A hardware/software device that sits between a trusted internal network and an untrusted network (like the Internet) to block unauthorized traffic and permit allowed traffic.

Three Core Functions:

Packet Filtering (Stateless): Inspects individual IP packet headers (source/destination IPs, ports, protocols, TCP flags) at the network/transport layer and applies simple allow/drop rules. It has no memory of past packets, making it vulnerable to spoofing.

Stateful Packet Filtering: Tracks active connection states and packet flows in both directions, caching session data so it can allow only packets belonging to an established, legitimate session.

Application Level Gateways (ALGs / Proxies): Inspects traffic all the way up to the application data payload layer, acting as a proxy server that prevents direct connections between internal and external hosts. While more secure, it requires high CPU power and application-specific proxy support.

4. Network Address Translation (NAT) & Port Address Translation (PAT)
The IP Address Shortage: IPv4's 4 billion address limit led to NAT as a solution to map private internal ranges (RFC 1918) to public IP addresses:

Class A: 10.0.0.0 – 10.255.255.255

Class B: 172.16.0.0 – 172.31.255.255

Class C: 192.168.0.0 – 192.168.255.255

Static vs. Dynamic NAT: Static NAT uses fixed one-to-one mappings (ideal for public web servers), whereas dynamic NAT maps internal hosts to temporary addresses from a pool of available public IPs.

Port Address Translation (PAT): Overloading technique that allows multiple internal hosts to share a single public IP address by translating and tracking unique source port numbers.

5. Deployment Architectures
Bastion Host: A single firewall placed directly between the internal network and the Internet; simple, but provides single-point-of-failure risk if compromised.

Demilitarized Zone (DMZ): A staging area separating public-facing servers (web, mail, DNS) from private internal resources (databases, file servers, user workstations).

Multiple Firewalls: Utilizes multiple devices to create segmented security zones (e.g., placing finance servers in a hyper-restricted internal zone).

Personal Firewalls: Desktop software monitoring inbound and outbound traffic on individual user devices, complementing antivirus protection.

6. Best Practices & Firewall Auditing
Hardening & Configuration Rules:

Implement a default-deny posture (block all traffic by default, only enable required services).

Block unauthenticated inbound traffic, incoming ICMP (ping) traffic, SNMP traffic, and private IP ranges at the border to prevent spoofing.

Limit services running on the firewall and keep OS patches up to date.

Change Control & Logging: All rule changes must go through detailed impact analysis and approval from a Change Control Board (CCB). Firewall logs must be securely stored, regularly analyzed, and cross-referenced with security monitoring tools.

Periodic Audits: Regular reviews must verify rule logic, check for conflicting rules across multiple firewalls, ensure temporary rule relaxations are revoked, and test rule integrity through penetration testing.

11:
Chapter 11: Intrusion Detection and Prevention Systems (IDPS) — Complete Journal Notes
1. Purpose & Core Differences (Firewall vs. IDS vs. IPS)
Beyond the Firewall: While firewalls only inspect packet headers to enforce basic allow/deny rules, an Intrusion Detection System (IDS) peels packets down to the data content layer to analyze payloads for malicious code.

IDS vs. IPS:

IDS: Passively monitors network behavior and detects attacks by alerting administrators.

IPS: An active extension deployed in-line that not only detects threats but proactively stops them in real-time.

2. Alert Evaluation Categories
True Positives: Correct alerts identifying actual malicious activity.

True Negatives: Correct alerts confirming normal, safe traffic.

False Positives: Incorrect alerts flagging safe, genuine traffic as an attack.

False Negatives: Dangerous oversight where malicious traffic goes undetected.

3. Types of Intrusion Detection Systems
Host-Based IDS (HIDS):

Installed as a software agent on a single end system to monitor event/system logs, registry changes, file integrity, and rootkits against a baseline.

Pros: Deep system-level protection with no network bandwidth impact.

Cons: Consumes host CPU/memory, depends on OS logging, and fails if logs are disabled or the HIDS server crashes.

Network-Based IDS / IPS (NIDS / NIPS):

Hardware/software sensors deployed on the network to continuously sniff traffic and protect multiple hosts simultaneously.

Pros: Excellent for catching network-wide threats like reconnaissance and Denial of Service (DoS) attacks.

Cons: Highly process-intensive and prone to false positives.

4. Detection Mechanisms
Signature-Based Detection: Compares traffic against a database of known threat signatures. Simple and effective for known attacks, but blind to unknown variants and requires daily updates.

Anomaly-Based Detection: Establishes a "normal" baseline profile during a training period and flags abnormal deviations (such as protocol anomalies, traffic bursts, or statistical DoS floods). Detects unknown threats but is vulnerable to false positives and learning malicious baseline activity.

Stateful Protocol Analysis Detection: Uses vendor-supplied profiles based on official standards (like IETF) to track valid TCP/authentication states across network and application layers.

5. Attack Types Detected
Reconnaissance: Port scans, ping sweeps, Nmap, MScan, and OS fingerprinting.

Denial of Service (DoS / DDoS): SYN floods, UDP storms, ICMP floods, Ping of Death, Smurf attacks, and Winuke.

Protocol & Application Anomalies: Illegal flag combinations, corrupt checksums, buffer overflows, SQL injection, shellcode, and unexpected port usages (e.g., HTTP on non-standard ports).

6. IDPS Active Response Actions
Block/Deny Packet: Automatically blocks a specific user's packets at the entrance.

Reset Connection: Sends TCP reset instructions to terminate malicious sessions (applicable to TCP only).

Drop Packet: Instantly drops intrusive packets so they never reach their destination.

Reconfigure Firewall: Automatically updates adjacent firewall access rules to lock out the intrusion source.

7. Deployment Modes
Passive Mode (Detection Only): Monitors a copy of network traffic without impacting live flow.

SPAN Mode: Connected to a switch's SPAN port to monitor passing traffic.

Tap Mode: Uses dedicated network hardware taps placed on a physical wire.

Active / In-line Mode (Prevention): Placed directly in the data path in real-time to actively block or drop malicious packets. Requires wire-speed processing capabilities and high-availability redundancy (dual sensors) to prevent single-point-of-failure network outages.

8. System Architecture & Defense-in-Depth
Key Components: Hardware sensors, a central event/log database, a management console (with alert viewers, incident generators, and reporting tools), and a signature update server.

Defense-in-Depth Strategy: Firewalls act as the initial security guard, IDPS serves as the surveillance system detecting header/payload violations, and anti-virus software keeps individual endpoints clean. Effective security requires this layered technology combined with active organizational response policies.