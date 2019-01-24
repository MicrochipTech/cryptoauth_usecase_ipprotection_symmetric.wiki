The porting for the custom platform depends upon two things:

## Cryptoauthlib Library:
- The library already supports a number of HAL (hardware abstraction layer) drivers created for different micro-controllers.
- If the required HAL driver is not there, one must develop the HAL driver depending upon their platform.
- The current application uses SAMD21 HAL which is already there in the CryptoAuthLib library (cryptoauthlib/lib/hal)

## Host Random Number Generation:
The host must be able to create a random 20-byte value to help seed the creation of challenges to the CrytoAuthentication device.
- This process is very platform-specific and the user must implement it using their platform's features.
- This can not be done using the CryptoAuthentication device's RNG, since part of the nonce must ceom from the host be be properly secure.
- The current application makes use of the ADC noise values as a seed to generate a random number.