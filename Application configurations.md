The configuration.h file has the default parameters used for configuring the application flow. The bold formated text is the default value in the application.If the user wants to use a different device with the use case application, they have to just enable **IP_PROTECTION_LOAD_CONFIG** and select the **CRYPTOAUTH_DEVICE**, so that the device is provisioned for the particular device configuration.




| __Condition__ | __Description__ | __Possible Value__ |__Mandatory__|
|---------------|-----------------|--------------------|-------------|
| IP_PROTECTION_LOAD_CONFIG          | This macro provides an option to do the provisioning of the device in the application|**1**,0              |False |
| CRYPTOAUTH_DEVICE           | The macro provides an option to select the CryptoAuthentication device for the communication       |**DEVICE_ATSHA204A**                                        DEVICE_ATECC508A DEVICE_ATECC608A|True |
|AUTHENTICATION_MIN_MSEC|The minimum wait period for Authentication to happen|   **1500ms**|True|
|AUTHENTICATION_RANGE_MSEC|The maximum wait time = AUTHENTICATION_MIN_MSEC + Random value of AUTHENTICATION_RANGE_MSEC|  **3000ms**|True|
