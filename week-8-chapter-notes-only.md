only chapter 8 notes:

The 3 Primary Types of Cryptography
For any encryption method, the two biggest challenges are Key Distribution getting keys to the right people) and Key Management managing a large volume of keys securely.

Symmetric Key Secret Key Uses a single shared key to both encrypt and decrypt.

Asymmetric Key Public Key Uses a pair of keys—one to encrypt, another to decrypt.

Hash Functions: A one-way mathematical transformation that turns data into a fixed-length string to verify data integrity.

<img width="750" height="197" alt="image" src="https://github.com/user-attachments/assets/0de1e623-2b03-480a-a60f-e2305cd2d452" />



Digital Sigs: Hash the message + encrypt hash with your private key. Proves YOU sent it and it wasn't tampered with.

PKI: The whole background system that makes public keys work at scale.

CA (Cert Authority): The trusted boss that issues the certificates.

RA: The ID checkers before you get a cert.

Digital Certs: Basically a digital passport linking a public key to a verified identity


<img width="667" height="463" alt="image" src="https://github.com/user-attachments/assets/98856125-3e4e-4702-902d-75703ecbe7b2" />


Network Crypto:

Encrypts data at the network layer, mostly used for building VPNs in Packet Tracer labs. (Transport mode encrypts data; Tunnel mode  encrypts the whole packet

SSH: Secure shell. Replaces old, unencrypted Telnet for remote admin command-line access.

Generating, storing, rotating, and destroying keys. if a private key gets leaked, the whole system is compromised and the cert has to be added to a CRL Certificate Revocation List

Key Stretching (Bcrypt/PBKDF2): Running a hash through an algorithm thousands of times so brute-forcing a password takes attackers way too long.