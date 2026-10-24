# Lecture (Mod 6)

# Module 6 – Crypto

## Vocab
* Cryptography: Converting readable information into secret, unreadable information using algorithms and keys.
* Plaintext: Readable, original data before encryption.
* Ciphertext: Unreadable data produced through encryption.
* Encryption: Converting plaintext into ciphertext.
* Decryption: Converting ciphertext back into plaintext.
* Transposition Cipher: Rearranges bits, bytes, or characters.
* Substitution Cipher: Replaces bits, bytes, or characters with other values.
* Symmetric Encryption: Uses one key to encrypt and decrypt data.
* Asymmetric Encryption: Uses a public key and a private key.
* Public Key: A key that can be shared freely.
* Private Key: A key that must be kept secret.
* Hash Function: A one-way function used to help ensure data integrity.
* Message Digest: The output produced by a hash function.
* PKI (Public Key Infrastructure): A system that uses digital certificates to help verify public keys and identities.
* Certificate Authority (CA): Issues digital certificates.
* Digital Certificate: Contains information about a public key, its owner, validity dates, and issuer.
* Cryptanalysis: The process of analyzing or attacking cryptographic systems.
* Brute Force: Trying every possible key combination.
* Frequency Analysis: Examining patterns and common frequencies in ciphertext.

## Notes

### Cryptography Basics
* Encryption mainly protects data confidentiality but can also support integrity and authentication.
* Encryption uses mathematical algorithms and digital keys to convert plaintext into ciphertext.
* Many ciphers use transposition, substitution, or a combination of both.
* Historical examples include the Caesar cipher, Vigenère cipher, Scytale, Jefferson disks, and Enigma.

### Symmetric Encryption
* Uses one shared key for both encryption and decryption.
* Stream encryption processes data bit by bit; block encryption processes data in blocks.
* Examples:
  * Stream: RC4.
  * Block: DES, 3DES, AES, IDEA, RC5, and Blowfish.
* Main issues include securely distributing and managing keys and verifying authentication.
* If the key is compromised, protected data may lose confidentiality.
* A Key Distribution Center (KDC) can help manage key distribution.

### Asymmetric Encryption
* Uses two mathematically related keys: a public key and a private key.
* Data encrypted with one key can be decrypted only with the corresponding other key.
* For confidentiality, encrypt a message using the recipient's public key.
* For authenticity, sign a message using the sender's private key.
* Examples include Diffie-Hellman, RSA, and DSA.
* Common uses include SSL/TLS, SSH, PGP, and digitally signed documents.

### Public Key Infrastructure (PKI)
* PKI helps establish trust in public keys through digital certificates.
* Certificate Authorities issue certificates containing information about the key and its owner.
* Certificates include the owner's identity, validity dates, and issuer.
* Certificates can be renewed or revoked, similar to driver's licenses.

### Hash Functions
* Hashes are one-way functions used to help ensure data integrity.
* Related terms include message digest and checksum.
* Examples include MD5, SHA, and MAC (Message Authentication Code).

### Cryptographic Attacks
* Ciphertext-only: The attacker has ciphertext and tries to determine the key.
* Known-plaintext: The attacker has some plaintext and uses it to help determine the key.
* Chosen-plaintext: The attacker encrypts selected plaintext and analyzes the results to learn about the key.
* Brute force: The attacker tries every possible key combination.
* Frequency analysis: The attacker looks for common patterns in ciphertext.