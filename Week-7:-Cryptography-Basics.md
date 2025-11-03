# Module #7: 'Cryptography Basics'
Lecture Slides: [Link](https://docs.google.com/presentation/d/1YITdV_2j2sLdoUkUhhCiexDNic4MF9XXOgMLwIJ0VXw/edit?slide=id.ge546415ea0_2_84#slide=id.ge546415ea0_2_84)
Date: 10/6 - 10/10



## Vocab --
### Cryptography
- The art of writing and solving codes
### Cryptology
- The study of cryptography
### Cipher
- Method/code used to disguise text
### Plaintext
- The original text
### Encrypt/Encode
- The process of disguising
### Ciphertext
- The disguised text
### Decrypt/Decode
- Removes the disguise
### Non-repudiation
- Ensure that the user performed the activity by providing proof that they cannot deny
### Multi-factor
- Needs to use 2 out of 3: what you know (username, password, pin, security question), what you have (key card, USB, phone, email), what you are (biometrics)
### Encryption Types
- **Symmetric Encryption**: One session key (used for data at rest encryption)
- **Asymmetric encryption**: Two different session keys (used for data in transit encryption), no need to exchange keys, but it is slow and requires more processing
### Ciphers
- Atbash Cipher: works by replacing each letter in a message with its mirror image in the alphabet, so the first letter (A) becomes the last (Z), the second (B) becomes the second to last (Y), and so on
- Ceaser Cipher: a simple substitution cipher where each letter in a message is shifted by a fixed number of positions in the alphabet to create a coded message
### Keys
- **Public key**: A key made available to anyone
- **Private key**: Only the key owner knows
### Data in transit
- Modern techniques use asymmetric encryption to start a communication and share a symmetric key going forward (SSL, TLS, SSH, …)
### Data at rest
- Can apply to the whole disk volume, or file encryption, usually using symmetric encryption. (Advanced Encryption Standard AES, …)
### Digital Certificates
- An electronic file that verifies the identity of a user, device, or website. Contains the public key for the connection. Signed by a certificate authority. Systems exchange certificates or public keys using SSL/TLS to establish an encrypted connection
### Hash functions
- An algorithm that computes a fixed bit length string from a block of data and is used to test the integrity of a file (MD5, SHA-1 {don't use}, SHA-2)
### Digital Signatures
- Ensures that a party cannot deny the sending of a message that they originated 




## Main Ideas --
- idea

## Useful Commands --

### Visuals -- 

