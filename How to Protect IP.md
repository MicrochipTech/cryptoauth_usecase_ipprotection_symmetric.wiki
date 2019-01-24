 # How to Protect the IP
 Customers can protect their IP by performing authentication with secret keys which provides both software and hardware protection. Microchip CryptoAuthentication devices offer hardware-based ultra-secure key storage to ensure that a product with the consumables it uses, firmware it runs, accessories that supports it, and the network nodes it connects to are not cloned, counterfeited, or tampered with. The devices can perform both the symmetric authentication and asymmetric authentication. Below are the different methods for implementing the IP protection.

# Different Methods for Protecting IP
## Multiple Challenge-Response Pairs
 When you use multiple challenge-response pairs, the system will choose a set of challenge/response pairs based on some algorithm in the system code. The number of challenge/response pairs is limited by the amount of space that a given system has to store the support code and challenge/response pairs.

 ## Chaining Challenge-Responses
 In the chaining challenge response technique, each response from the CryptoAuthentication device can be fed back out as the new challenge. At some point the response would be evaluated and checked so that the authentication is verified successfully. By not evaluating the response each time the system gets the response from the client, the chain could execute a specified number of rounds without triggering a negative effect. If a hacker were monitoring the bus and failed the authentication check, they would not know which challenge/response was invalid.

 ## Move the Challenge to TempKey
 In this example technique, a challenge could be stored in a reserved register of the CryptoAuthentication device. The MAC command could be run on the stored challenge and the response then could be sent back to the system. This additional step makes it much harder for a would-be hacker to pair a given challenge to that response.

 ## Rolled Key Mechanism
 Instead of using a “static” key in the authentication calculation, the rolled key function in the CryptoAuthentication device adds security by changing the key value used in the calculation. This is accomplished by combining some seed values and creating a new key. The seed value could be derived from a variety of sources including the unit’s serial number, a time stamp or an internally-generated random number. This new key would permanently remove the original key. After the key has been changed, there is no way to recover the original key. Instead of using the challenge and response mechanism as the primary source of protection, the keys themselves now become that protection

 ## Firmware Encryption
 The MCU firmware in non-volatile memory (NVM) should be completely encrypted and the secret key for decrypting the firmware should be in the CryptoAuthentication device. The bootloader should be able to get the key from the device, decrypt the firmware and run from RAM. This type of implementation is not suitable for all the platforms and is limited to certain architecture.
