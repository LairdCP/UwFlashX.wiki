## Acquiring Pinnacle 100 firmware

Firmware for the Pinnacle 100 can be downloaded from the [Pinnacle 100 product page](https://www.lairdconnect.com/wireless-modules/cellular-solutions/pinnacle-100-modem) and will comprise of a zip file with the firmware and supporting files. Note that there are different firmware packages for just the bootloader or for the AT hosted mode firmware or modem updates - please ensure you select the correct firmware package that you want to use. Alternative you may use your own firmware update packages.

Extract the .ubu file from the firmware zip file and place it somewhere on your PC.

## Setting up UwFlashX

If the Pinnacle 100 has a user application on it already and is being updated to a different application which is signed with a different key, then the module will need to be restored to factory defaults before upgrading firmware through UwFlashX. Refer to the Pinnacle 100 Programming Guide document on the product website.

Once the Pinnacle 100 module is ready for a firmware update, open UwFlashX and select the .ubu upgrade file by clicking the '...' button and then selecting the correct serial port for the connected module. Configure the Pinnacle 100 specific options by:

* Changing bootloader entrance method to 'FTDI reset (Pinnacle 100)'
* Setting the bootloader baud to 115200
* Ensuring the 'Send UART BREAK prior to upgrade' checkbox is unticked

Once configured, UwFlashX should look similar to:

![UwFlashX_Configuration](http://uwterminalx.lairdconnect.com/Github/UwFlashX/UwFlashX_Pinnacle100.png)

## Running UwFlashX

Once UwFlashX has been configured, start the upgrade process by clicking the 'Begin Update' button and the upgrade should be applied to the module.

## After Upgrading Firmware

After Pinnacle 100 firmware has been transferred to the module, the device will reboot and will upgrade any parts that need to be updated - this may take up to 1 minute for non-cellular modem firmware updates and may take upwards of 15 minutes for cellular modem firmware updates. The status of an update can be monitored by looking at LED4 on the Pinnacle 100 development board, if the LED is fading in and out then the module is in bootloader mode, if it is blinking then it is busy upgrading firmware.

## Possible Issues

Note that hardware flow control is required to upgrade Pinnacle 100 modules, if a module is on a custom board and these lines have not been fitted, you will be unable to upgrade the module firmware.