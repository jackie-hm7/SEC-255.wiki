# Lecture (Mod 5)

# Module 5 – Malware

## Vocab

* Malware: Malicious software that can harm or compromise systems.
* Virus: Malware that can self-replicate or copy itself.
* Worm: Malware that automatically spreads without human interaction.
* Advanced Persistent Threat (APT): A sophisticated, sustained attack that maintains an undetected network presence to steal sensitive data.
* BotNet: A network of malware-infected computers controlled by an operator.
* Adware: Malicious software that displays advertisements to generate revenue.
* RootKit: Software designed to give attackers control and potentially deliver additional malware.
* Keylogger: Software or hardware that records what a person types.
* Trojan: Malware that disguises itself as legitimate software.

## Notes

### Viruses

* Viruses can spread through devices and networks.
* They can cause lag or slow processing.
* Some viruses can be seen in Task Manager.

### Advanced Persistent Threats

* APTs establish an undetected presence in a network for a prolonged period.
* They are usually designed by nation states or organizations.
* Examples include Wicked Panda, Sandworm, Fancy Bear, and OceanLotus.

### Worms

* Worms can automatically replicate and spread across networks without user interaction.
* Signs can include slow systems, altered or missing content, program crashes, and unknown emails.
* Examples include ILOVEYOU, Morris, MyDoom, and Storm Worm.
* Worms can spread through email, instant messaging, file sharing, remote execution, remote file access, and remote login.

### BotNets

* A botnet is made up of infected computers controlled by a bot herder or operator.
* Each infected device is called a bot.
* High resource usage by an unknown process can help identify a botnet.
* Examples include ZeuS, Storm, 3ve, and Mirai.

### Adware

* Adware displays advertisements to generate revenue for its author.
* It can analyze websites visited, display advertisements, redirect browsers to unsafe sites, or contain Trojans and spyware.
* Signs include performance changes, unexpected pop-ups, and browser tools or extensions that were not installed by the user.
* Examples include Bundlore, Judy, Simbad, and ShiftyBug.

### Rootkits

* Rootkits can give malicious actors control of a computer, network, or application.
* They can set up a backdoor and deliver additional malware.
* They may cause system instability, slower performance, or frequent crashes.
* Examples include Spicy Hot Pot, Olmasco, Cloaker, and Vanquish.

### Keyloggers

* Keyloggers record every keystroke made on a device and send the information to an attacker.
* They can be physical or digital.
* Possible signs include slow browsers, lagging mouse movements, or disappearing cursors.

### Trojans

* Trojans disguise themselves as legitimate code or software.
* Once inside a network, attackers can perform actions that a legitimate user could perform.
* They can export files, modify data, delete files, or alter device contents.
* Trojans can sometimes be identified by checking running programs, slow computer performance, or unfamiliar files and executables.
* Examples include Andromeda, Zeus Trojan, DarkComet, and Gh0st RAT.

# Chapter 8 – Cryptography

## Vocab

* Cryptography: Converting plain text into ciphertext and back again.
* Encryption: Converting plain text into secret coded text.
* Decryption: Converting ciphertext back into plain text.
* Ciphertext: Encrypted, unreadable text.
* Cryptanalysis: Analyzing and breaking encryption keys.
* Cryptology: The study of cryptography and cryptanalysis.
* Symmetric Key: Uses one shared key for encryption and decryption.
* Asymmetric Key: Uses a public key and a private key.
* Hash Function: Converts data into a fixed-length value that is normally not reversible.
* Digital Signature: A digital method used to verify authenticity and integrity.
* Digital Certificate: Provides an electronic identity for secure transactions.
* Certificate Authority (CA): Issues and verifies digital certificates.
* Public Key Infrastructure (PKI): Infrastructure used to securely transact using public-key cryptography.
* HMAC: Keyed-hash mechanism used for message authentication.

## Notes

### Cryptography Basics

* Cryptography protects data from unauthorized users.
* Information security focuses on confidentiality, integrity/authenticity, and availability.
* Encryption protects plain text by converting it into ciphertext.
* Decryption converts ciphertext back into readable plain text.
* Cryptography is used for online shopping, money transfers, digital signatures, credit card payments, and other secure transactions.
* Cryptography can protect confidentiality, integrity, and authentication.

### Cryptographic Algorithms

* Cryptographic algorithms use mathematical functions and keys to encrypt and decrypt data.
* The three main types are symmetric key, asymmetric key, and hash functions.
* Key distribution means securely getting keys to the people who need them.
* Key management involves managing large numbers of keys and giving the correct key to the correct user.

### Symmetric Key Cryptography

* Uses one secret key for both encryption and decryption.
* The sender and receiver must both have the same key.
* Stream mode encrypts data bit-by-bit or byte-by-byte.
* Block mode encrypts blocks of data.
* DES and AES are examples of symmetric algorithms.
* DES has known weaknesses and is no longer considered secure.
* AES uses 128, 192, or 256-bit keys.
* Key distribution is a major challenge because the secret key must be shared securely.
* A Key Distribution Center (KDC) can distribute shared keys to authenticated users.

### Asymmetric Key Cryptography

* Uses a pair of keys: a public key and a private key.
* The public key can be shared, while the private key remains secret.
* Public keys can encrypt data that only the corresponding private key can decrypt.
* Public key cryptography reduces the problem of securely distributing secret keys.
* It can provide confidentiality and authentication.
* Common algorithms include RSA, Diffie-Hellman, DSA, and ECC.
* RSA was developed by Ron Rivest, Adi Shamir, and Leonard Adleman.

### Digital Signatures

* Digital signatures help verify the authenticity and integrity of a message.
* The sender uses their private key to create the signature.
* The receiver uses the sender's public key to verify it.
* Digital signatures can provide authenticity and non-repudiation.

### Public Key Infrastructure

* PKI allows users to securely transact using public key cryptography.
* A Certificate Authority (CA) issues and verifies digital certificates.
* A Registration Authority (RA) verifies the identity of users before certificates are issued.
* A Certificate Management System manages certificates, including publishing, renewing, and revoking them.
* Digital certificates provide electronic identification for secure transactions.

### Hash Functions

* Hash functions create a fixed-length value from data.
* Hashing is generally one-way and is not normally reversible.
* Hashes can be used for passwords, file integrity, digital signatures, virus detection, and intrusion detection.
* If data changes, its hash value should also change.
* Salting adds a random string to a password before hashing to make cracking more difficult.
* Common hashes include MD5, SHA-1, SHA-2, and SHA-3.
* MD5 is prone to collisions.

### Common Cryptographic Algorithms

* Symmetric algorithms include DES, Triple-DES, AES, RC4, Blowfish, Twofish, Camellia, and others.
* Public-key algorithms include RSA, Diffie-Hellman, DSA, and ECC.
* SHA-2 includes SHA-224, SHA-256, SHA-384, and SHA-512.
* SHA-3 was developed as an alternative to SHA-2.
* Symmetric cryptography is mainly used for privacy and confidentiality.
* Public-key cryptography can provide confidentiality, authentication, and non-repudiation.
* Hash functions are mainly used for data integrity.

### Other Cryptography Applications

* IPSec provides confidentiality and authentication at the IP layer.
* HMAC provides message authentication using a hash function and shared secret key.
* PGP can be used for email and file storage.
* SSL and TLS provide secure communication over networks.
* X.509 is used for digital certificates and PKI.
* Disk encryption protects data stored on hard drives, USB drives, and other storage devices.

### Attacks on Cryptography

* Rubber Hose Attack: Obtaining a secret key or password through force.
* Ciphertext-only Attack: The attacker has ciphertext and tries to find the encryption key.
* Known-plaintext Attack: The attacker has some plaintext and uses it to try to find the key.
* Chosen-plaintext Attack: The attacker chooses plaintext and analyzes the resulting ciphertext.
* Adaptive Chosen-plaintext Attack: The attacker chooses later plaintext based on results from earlier outputs.
* Brute force and frequency analysis can be used to try to break encryption keys.