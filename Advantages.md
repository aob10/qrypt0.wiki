## Advantages

- qrypt0 offers effective protection against remotely injected malware which can circumvent the encryption and leak the plaintext before it is encrypted. 
- qrypt0 reduces message security to the physical security of the isolated machine. This physical security is required to exclude locally injected malware. 
- qrypt0 makes side-channel attacks harder since an isolated machine leaks much less information on timing and power consumption of encryption than a connected machine. 
- qrypt0 is simple in design. All code is open source. The bash scripts on the isolated machine consist of only 500 lines. The cryptography packages GPG and openssl are only used for the blockcipher AES, hash functions and the hash based message authentication HMAC.
- qrypt0 is simple to use. A key must be exchanged before use of the system, but no handling of secret and public keys is required.