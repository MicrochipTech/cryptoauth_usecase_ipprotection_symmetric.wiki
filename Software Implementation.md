The use case is provided to demonstrate how the IP can be protected using the CryptoAuthentication ATSHA204A device. The application performs symmetric authentication at random intervals with the CryptoAuthentication device. The authentication done here is a challenge-response method.

## Design Considerations
The SAMD21 MCU is used as a host for this use case. For the authentication sequence, the host needs to send a random challenge to the device.
-   The noise values of the different analog sources in SAMD21 are read and is used as seed for the C library random number generator.

-   Authentication happens between the application and the CryptoAuthentication device at a random interval between 1.5s & 4.5s and is user configurable in the application.

-   Execution log of the application is provided on debug console and/or OLED.

-   The status LED of the SAMD21-XPRO board is designed to provide the user the application status. Below are the different LED patterns.

    **Single Blink** – The application is in the device provisioning process.

    **Double Blink** – The application is authenticated successfully.

    **Triple Blink** – The application fails to authenticate and stops its execution.

- By default, the application is configured for the ATSHA204A device, but it can be changed to different CryptoAuthentication devices in the application configuration. Refer section 3.2.4.
- The authentication sequence between the application and the device is done by the “Move the Challenge to TempKey” method.
- The symmetric diversified key used for the authentication is calculated from the master secret key and the device serial number.
- The master secret key is stored directly in the application and the user should take on how they want to store it in their application.

###### Note: Since the master secret key is used in deriving the symmetric key, user should take care in storing the key in their application. Techniques like code obfuscation are possibilities, but are out of the scope of this guide.


## Symmetric Authentication Flow
The CryptoAuthentication device supports different modes of operation with MAC command. The mode used here is “Move the Challenge to TempKey” where the host sends a random seed to the device and the device generates a nonce (number used once) which incorporates it. The generated nonce here is the challenge. The application sends the MAC command to the device to generate response with the challenge and the symmetric diversified key in it. The generated response is sent to the application and the application performs the same operation done on the device side to generate the response. Finally, the application compares the response from the device and its own calculated response to authenticate.
The Figure explains the flow for the Symmetric Authentication devices.
<img src="Images/symm.jpg" height="700">

## CryptoAuthentication Device Provisioning
CryptoAuthentication devices can be configured depending upon the user application. The configuration for the device in this use case is designed to have the symmetric diversified key in slot 6 and it cannot be read or written after the device is provisioned. The symmetric diversified key generated is diversified with the help of the secret key and the serial number of the device.

## Microchip Provisioning
Trust cannot rely only on the device but also on the manufacturing process. Exploiting third party weaknesses is one of the top targets for hackers. Isolating keys and secrets from manufacturing is equally vital. Customers can leave this burden to Microchip's secure factories and leverage our trusted provisioning service.
In a mass production environment, a secret exchange between Microchip's customer and our secure provisioning service occurs. The device secret data are provisioned in our secure factories using HSMs (Hardware Secure Module) with the CryptoAuthentication device.
