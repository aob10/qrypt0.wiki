The plaintext is encrypted by GPG using an AES256 blockcipher and authenticated by a hash based message authentication code HMAC. The user is required to enter the same key for both encryption and authentication since another hash derivation makes sure that the two keys for the blockcipher and for the HMAC are different.

## Prototype properties
* The system as it is included here is designed to deal with expected input from the user. There are few safeguards against sloppiness or misbehaviour. While this can be seen as a liability, it is also responsible for the very small amount of code and therefore system simplicity. 

* If the bash script or the programs it starts get aborted for whatever reason, the user has to make sure already decrypted plaintext is securely erased. 

* The system expects filenames not containing spaces or characters which have to be escaped. On a completely isolated machine, this seems a reasonable requirement. 

## Message format

Plaintext format: 

    `b5dd2a982828d0590e3a95a70881ab5c523e9701cd162abe19f67cd5b549cdfa       HMAC authentication`

    `-07Oct13-09.14.00							timestamp		
	`
    `message number: 1							counter`

    `plaintext message							plaintext`

    `in two lines`

    `endOfFile								marker for plaintext end`

    `r5sqMtC... Yg8Pj4Q==						          pad`

Authenticated are the plaintext, the counter and the timestamp. In the notation of the bash script, the authentication of this message uses `sessionKey=doNotUseWeakPassphrases`


Ciphertext format:

    `-----BEGIN PGP MESSAGE-----				        starting marker`

    `jA0ECQMK... 						        cipher text`

    `... =YksV                                                           `

    `-----END PGP MESSAGE-----				                end marker`

