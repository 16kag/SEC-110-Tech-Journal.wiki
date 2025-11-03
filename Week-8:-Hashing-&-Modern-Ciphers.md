# Module #8: 'Hasing & Modern Ciphers'
Lecture Slides: [Link](https://docs.google.com/presentation/d/1iq4DuIDijIqAeQjh442gWxf8IAg_s3Ko1Kktqag668o/edit?slide=id.ge546415ea0_2_84#slide=id.ge546415ea0_2_84)
Date: 10/13 - 10/17



## Vocab --
### Hash Function
- Maps digital data of arbitrary size to digital
### Cryptographic hash functions
- Considered practically impossible to invert or find collisions
### Collision resistant
- Impossible to find two inputs that have the same value
### Pseudorandomness
- The outputs pass tests designed to detect not truly random, but imitating randomness
### Password files
- Hashes of passwords are stored in password files. No one can see the plain password, which provides an extra layer of security in case the password gets stolen.
### Digital signatures
- When you sign messages digitally, the hash value of the message is encrypted instead of the message itself. This allows messages of arbitrary lengths to be signed.
### File signature
- Related to virus detection, hashes serve as a fingerprint or signature for a file. You can differentiate between one Notepad.exe from another. Hashes are used to verify downloaded files.
### intrusion/virus detection
- A change in the hash value of a file may indicate an intrusion or a virus
### Hash Algorithms
- MD4 (message digest algorithms): 128-bit digests; used in TLS certificates
- MD5: Security is severely compromised, not suitable for cryptographic use
- SHA-1 (secure hash algorithm): Designed by the NSA, published by NIST in 1993 as Federal Info. Processing Standard
- SHA-2: Designed by the NSA. Published by NIST in 2001 as Federal Info. Processing Standard
### Salting
- The idea of Cryptographic Salt is to add a string of random characters to a password before it is hashed and stored to create an extra layer of randomness.
### Rainbow tables
- A rainbow table is a password-cracking tool that uses a table with precomputed hash values to crack the password hashes in a database.
Salting helps prevent rainbow table attacks by ensuring that the same password used by two users will not return the same value because of the random salt value.
### Encryption
- RSA encryption: A public key system that uses a pair of keys to secure digital communication.
- AES encryption: An algorithm that takes a fixed-size input and makes a ciphertext of 128/192/256 bits.
### Online Certificates
- SSL/TLS certificates: Verification for a website’s encrypted connections for a secure online connection.
- SSH certificates: Verification for a website’s encrypted connections for a secure online connection.
### Steganography 
- The practice of concealing information within another message or physical object to avoid detection
### Hiding in plain sight
- Invisible ink
- Embedding a picture
- Masking an audio file
- Inserting data into a video frame
- Hiding text in whitespaces
- metadata





## Main Ideas --
- idea

## Useful Commands --

### Visuals -- 
<img width="1024" height="633" alt="image" src="https://github.com/user-attachments/assets/838e05f0-a05d-40d4-9572-ba8073cbba90" />
<img width="960" height="521" alt="image" src="https://github.com/user-attachments/assets/32c982b4-15f8-4ae6-9865-7a594f5b11a9" />


