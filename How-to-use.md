## Isolated machine:

- Open Terminal, change into the directory containing the bash scripts.
- Set the contents of the file messageCounter to 0 when the key is changed.
- Start program with `./isolatedM`
- Choose between three options: encrypt, decrypt and quit.
- For encryption, move the plaintext file into this directory. Note that the plaintext file will be erased after encryption and only the ciphertext retained in the directory `cipherTextSent`. 
- After decryption, the plaintextfile is displayed on standard output and then immediately erased. Only the ciphertext of the message is retained on secondary storage in the directory `cipherTextReceived`. 
- For both, note that the key is echoed on screen when typed in.  


## Connected machine:
- Open Terminal, change into the directory containing the bash scripts.
- Start program with `./connectedM`
- Choose between three options: ciphertext to QR code, scan QR code, quit. 
- 'Ciphertext to QR code' is used to display incoming ciphertext to allow the isolated machine to scan it in. 
- 'Scan QR code' scans a QR code from the screen of the isolated machine. 


##  Length of message
When scanned in from a printout, a QR code containing about 2000 characters can be scanned in easily using the integrated camera. 

Experiments show that including GPG formatting, natural English text of 2200 characters result in a GPG ciphertext of about 2000 characters. When a high-entropy string is encrypted, the length of 1700 characters is lengthened to about 2000 characters. 

This suggests a limit for the length of a message of 1700 characters. This is realistic since a plausible use for qrypt0 is the transmission of key material for other systems. 

From the length of 1700 characters, we deduct another 115 characters for the length of the authentication, the timestamp, a four-digit message number and the string 'endOfFile' to arrive at a message length of 1635 characters. 


## Choice of key
The system uses only symmetric encryption and therefore requires a pre-shared key.  

The choice of a good key is crucial for the security of the system. The key consists of 256 bits, which are hashed from the passphrase. For maximum security, the passphrase needs the same entropy of 256 bits. If the passphrase consists only of hexadecimal digits, this amounts to a string of 64 characters. The maximum entropy is only achieved if every digit has the same chance of being chosen in all 64 positions. If writing out 64 characters by hand is not considered random enough, a comparatively simple method is the throwing of dice. Two suppliers for 16-sided dice are <a href="http://www.gamescience.com/D16--16-Sided-Dice_c_20.html">gamescience</a> and  <a href="https://www.thediceshoponline.com/cat/41/sides/13/d16">diceshop</a>.