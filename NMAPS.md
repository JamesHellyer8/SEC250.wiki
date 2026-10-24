

Network Scanning

Objective:
This lab is to help get you used to using the programs NMap/ZenMap and netcat for network scanning. Network scanning can reveal a lot about the weak spots for a network, allowing us to patch them before they can be exploited.
Setup:
Before beginning your Nmap scans, start a WireShark capture and filter for your IP address.

Nmap - Instructions:
Start ZenMap, then target 10.0.17.1-254 with a ping scan (beneath the Profile tab).

Click “scan”. You should get a list of devices that are responding to the ping.
Stop your wireshark capture and save it.
Next, choose a target range that includes 3 of the hosts that were up and scan. Make sure to choose a range that includes the one with the most open ports.

Select Quick scan plus under profile. Be sure to note the commands being used for NMap in the command window.
Copy the command in the below, then break down what the options are. To find the options, select the Profile tab at the top of the screen, then Edit. Look through all the tabs to see all the options.

Deliverable 1: Below, create a table with the options and descriptions of what they do.

Start a new Wireshark capture
Launch the scan.
Deliverable 2: Fill out the following questions with screenshots for all of the hosts you scanned (should be three total).
What is the IP?
Host 1 10.0.17.7
Host 2 10.0.17.8
Host 3 10.0.17.13
What ports were open?
Host 1 21/tcp 22/tcp 80/tcp 139/tcp 443/tcp 445/tcp 3306/tcp 8080/tcp
Host 2 0
Host 3 0
What services were running on open ports?
Host 1 Vsftpd 3.0.5 openSSH 10.4p1 Debian, Apache httpd 2.4.68, Samba smbd 4, MariaDB 10.3.23
Host 2 0
Host 3 0
What is the OS?
Too many fingerprints 
Too many fingerprints 
Too many fingerprints 
How many filtered ports were there?
Host 10
Host 2 0
Host 3 0
How many closed ports were there?
Host 1 9
Host 2 100
Host 3 100
Stop your wireshark capture and save it.
Find a partner. Both of you should start a new service on the VM using Netcat.
Open up an instance of Terminal with Root permissions.
Then, run the command netcat -l -p 5555. This will start an instance of netcat in listening mode. If you wish, you can choose a port between 1025 and 65535.

Leave this window open. If it’s closed, the program will stop running. Then, run an Intense Scan with UDP in Zenmap of your IP.
Start a new Wireshark capture.
Scan each other with an Intense Scan with UDP profile. Note: Only let the service scan run for about 15 mins. Then cancel. A full UDP scan in our environment took an hour while no one else was running a scan… so don’t do that.

Deliverable 3: 
What additional information could you find out about the services the hosts were running? 
I was able to see the specific port bindings, state, and the network listener service actively bonded to the target machine.
What port number do you see, and can anyone else in the class see it? Be sure to include screenshots.
Port number 5555/tcp
And yes others can se it anyone that was trying to run a scan against that IP can see that port 5555

Stop your Wireshark capture and save the file. 
Deliverable 4:
Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? What does the presence or absence of a handshake tell you about whether a port is open or closed?
I do not, because Quick Scan Plus uses a TCP scan. Nmap immediately responds with a reset pack instead of a final ACK to avoid a 3 way handshake 
Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?
Yes, it stands out clearly when looking at the packets hitting my partner's IP
If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators.
If a defender reviewed this capture the main indication would be the high SYN flooding and the massive reset activity, a single source IP firing off a lare amount of SYN packets in a very short window, also a high foloume of RST packets coming back form a large target host in response to connection attempts on closed ports 
Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?
The I/O graph shows a massive traffic spike shooting up to nearly 2,000 packets a second during the scan compared to a completly flat line of normal background activity. This extreme burst in volume shows that an Nmap scan is loud on the wire making it reconginzable to network defenders 

Deliverable 5: Research & Reflection
From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?
The main risks are exposed database file-sharing services, unencrypted cleartext protocols such as FTP, and an unnecessarily broad attack surface. You can address these by tightening firewall rules, forcing encrypted protocols like SFTP, and shutting down unused ports.
How does network scanning help both attackers and defenders? What does this tell you about regular security audits?
Attackers scan to find unpatched software and open entry points, while defenders scan to spot and fix those exact vulnerabilities first. Because network setups change over time, doing regular security audits is necessary to keep systems patched before attackers are able to get through.
What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real-world scenario?
A quick scan plus uses fast TCP SYN scans to quickly map out live hosts, while an intense scan plus UDP performs a deep, slow scan of both TCP and UDP ports. You would use Quick scans for inventory checks and an intense scan for a scheduled thorough vulnerability audit.
Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?
A port shows as filtered when a firewall or access control list drops Nmap's probe packets before they reach the host. This tells me that active security rules are blocking the unauthorized network probes.
Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?
Firewalls act as the initial procession, IDPS serves as the system that watches for payload violations and anti virus software keeps individual endpoints clean. Effective security requires this layered technology combined with other response polices in place.
Turn in a link to this lab in your tech journal on Canvas as the deliverable.
