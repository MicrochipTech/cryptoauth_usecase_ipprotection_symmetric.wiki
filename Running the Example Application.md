1. Open the provided project in Atmel studio and build the project.

2. Flashing the Firmware to SAMD21 Xplained Pro board
    1. From the menu select the **Tools** tab click the **Device Programming**
     menu selection.
    2. From the Device Programming window, select
    the tool (for instance EDBG) ,the device ,interface and click **Apply**.
    3. Click the **Memories** tab and erase the chip by
    clicking the **Erase now** button.
    4. In the Flash field, fill in the path to the IP protection image and click the **Program** button.

3. Insert a new CryptoAuth-XPRO socket kit with device to EXT2 and OLED1 XPRO board to EXT3 connector of the SAMD21 XPRO board

4. Connect the USB cable from the PC to the “Debug USB” Port of the SAMD21 Xplained Pro board.
    1.  Open the serial terminal application such as TeraTerm or PuTTY, configure and open the port Atmel Corp EDBG USB Port for 115200 baud with 8 data bits, no parity and 1 stop bit. This is to show any debug log of the application.
    2.  Once programmed, the application should start, and displays the information on the serial console and OLED.

5. If the device is not provisioned, the status LED does a single blink continuously on the SAMD21 Xplained Pro board and application prompts user to press the SW0 button as in the below figure.
   <img src="Images/device_not_provisioned.jpg" >

6. Press the SW0 button on the SAMD21 Xplained Pro board and the device provisioning starts.
Once provisioning is done successfully, the application displays the log in both Console & OLED as in the below figure. The provisioning process is one time.

<img src="Images/device_provisioned.jpg" >

7. The application prompts user again to press the SW0 button to continue the application and next time when the application starts, it skips step 4,5 & 6.
:warning: **Provisioning in the application is not recommended**

8. Application initially starts first authentication with the device and applications wait until the first authentication succeeds. Below is the authentication success process log:
<img src="Images/authentication_success.jpg" >

9. After the initial authentication, the main tic-tac-toe application starts, and now authentication process takes place at random interval continuously between the application and CryptoAuthentication device.

10. Now remove the CryptoAuthentication device from the SAMD21 Xplained Pro board and the authentication should now fail. When that happens, the application stops at the current point and fails to run after that. Status LED blinks thrice to show the authentication failure status.

11. Again if the CryptoAuthentication device is connected to SAMD21 Xplained Pro board, authentication succeeds and the application resumes from the current point.
