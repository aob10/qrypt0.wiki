The plaintext is encrypted by GPG using an AES256 blockcipher and authenticated by a hash based message authentication code HMAC. It is secure for the user to enter the same key for both encryption and authentication since another hash derivation makes sure that the two keys for the blockcipher and for the HMAC always differ.

## Prototype properties
* The system as it is included here is designed to deal with expected input from the user. There are few safeguards against sloppiness or misbehaviour. While this can be seen as a liability, it is also responsible for the very small amount of code and therefore system simplicity. 

* If the bash script or the programs it starts get aborted for whatever reason, the user has to make sure already decrypted plaintext is securely erased. 

* The system expects filenames not containing spaces or characters which have to be escaped. On a completely isolated machine, this seems a reasonable requirement. 