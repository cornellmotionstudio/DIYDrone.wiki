### Hardware Required
- 1x RadioMaster Controller (know the model name)
- 1x Assembled drone with a receiver installed
- 1x USB-C to USB-A or USB-C to USB-C depending on the needs of your computer

### Software Required
Please install the latest version of all of the following software:
- [EdgeTX Buddy](https://buddy.edgetx.org/), this is just a link (no need to download)
    - To update the radio to the latest version of EdgeTX, the operating system on our radios
- [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases)
    - To update the ELRS transmitter and receiver to the latest version of the ELRS protocol
    - Be sure to download the version that matches your computer (`.exe` for Windows, `.dmg` for Mac)

### Part 1: Updating the Controller Software

__Step 1:__ Open EdgeTX Buddy. Keeping the radio controller turned off, plug in the USB-C cable into the top port.

__Step 2:__ Select the latest firmware version and then under the radio model, select your radio controller model. Press the `Flash via USB` button to start the updating process.

> [!NOTE]   
> Check which firmware version is in your radio controller and write it down to [check for compatibility](https://www.expresslrs.org/quick-start/binding/#compatibility-check). Refer to [radio controller firmware](https://www.expresslrs.org/quick-start/transmitters/firmware-version/) and [receiver firmware](https://www.expresslrs.org/quick-start/receivers/firmware-version/) version documentation to check.

__Step 3:__ On the second page, click on `Add new device` and wait for the connection selection pop up. Unplug and replug the USB to your controller to see which device to select. In this example, `STM32 BOOTLOADER` was the radio controller. This may not always be the case however. ![alt text](controller-software3.png)
- If the device does not pop up in the list, there may be a driver issue. If possible, please try to flash using another computer or browser.

__Step 4:__ Click `Start flashing` and wait for the updating process to finish. After the process is complete, unplug the radio from the computer.

### Part 2: Updating the Drone Receiver ELRS

I strongly recommend referencing this guide: https://www.expresslrs.org/software/updating/wifi-updating/

__Step 1:__ Open [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases). Select the latest firmware version under the `Releases` drop-down. Next, under the `Target` section, in the `Device category` drop-down select `Happymodel 2.4 GHz`, and in `Device`, select `HappyModel EP1/EP2 2.4GHz RX`. In `Flashing Method`, choose `WIFI`. Configure `Device options` as shown in the image below. Under `Flashing Options`, press the `BUILD` button and the building will commence. 

> [!NOTE]   
> The binding phrase in the image is `Dylan2` however any binding phrase works. This procedure works for any drone, not just Dylan. If you choose a different binding phrase, be sure to keep note of what it is. 

<img width="1359" alt="Screenshot 2023-12-14 at 11 47 06" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/b301cbb2-5b1e-4ce8-81eb-0f3a9e4e7bd1">

<img width="1111" alt="Screenshot 2023-12-14 at 11 51 00" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/b7a6751e-601d-42e7-adef-7980ead5bbba">

__Step 2:__ After the build is complete, a finder or file explorer window will pop-up with the resulting firmware.bin file. Keep this tab open.

<img width="1138" alt="Screenshot 2023-12-14 at 11 52 10" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/5c64923c-d7c9-4743-b77b-54492822775a">

__Step 3:__ Plug in the battery to the drone, and wait for the lights on the receiver to start blinking rapidly. This should occur after approximately one minute, meaning the receiver is now in WiFi mode. With your computer, connect to the receiver's wifi network called `ExpressLRS RX` with network password `expresslrs`.

__Step 4:__ Once the connection is successful, a webpage will popup. If the webpage does not popup, go to your web browser and enter `10.0.0.1` in the browser address. Select the `update` menu and drag the file into the firmware file attach box. Then, press the `Begin Flashing` button. The WiFi will disconnect before the update status reaches 100%, this is normal. 

__Step 5:__ Unplug the battery and then plug it back in, waiting another minute to connect to the receiver once more. Once connected, verify that the firmware version matches the one that was just flashed on it. If not, repeat Steps 1-4. Under `Binding Phrase`, type in the binding phrase you would like to use. In our case, we used `Dylan1` for Dylan 1 and `Dylan2` for Dylan 2. Also enable `Model Match`. Press the `Save Changes` button and the receiver will reboot. You can now disconnect power, and the receiver updating and configuration is now complete. 

### Part 3: Updating the Controller Transmitter ELRS

I strongly recommend referencing this guide: https://www.expresslrs.org/quick-start/transmitters/rm-internal/

This is similar to the steps above for the ELRS receiver configuration. 

__Step 1:__ Open [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases). Select the latest firmware version under the `Releases` drop-down. Next, under the `Target` section, in the `Device category` drop-down select `RadioMaster 2.4 GHz`, and in `Device`, select the corresponding model (ex. `RadioMaster Boxer Internal 2.4GHz TX`). In `Flashing Method`, choose `WIFI`. Under `Flashing Options`, press the `BUILD` button and the building will commence. Do not change any device options, they should follow the same configuration settings as the Drone Receiver from the last part.

<img width="1373" alt="Screenshot 2023-12-14 at 12 06 41" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/4a424e04-78b0-4ba0-b6e0-183b36dd6775">

__Step 2:__ After the build is complete, a finder or file explorer window will pop-up with the resulting firmware.bin file. Keep this tab open.

__Step 3:__ Turn on the controller by holding down the power button for a few seconds. Then, press the `SYS` button on the controller and select the first item in the menu by pressing on the scroll wheel. It should contain something along the lines of `ExpressLRS`. Once in the menu, scroll down to the `Enable WIFI option`. With your computer, connect to the transmitters's wifi network called `ExpressLRS TX` using network password `expresslrs`.

__Step 4:__ Once the connection is successful, a webpage will popup. If the webpage does not popup, go to your web browser and enter `10.0.0.1` in the browser address. Select the `update` menu and drag the file into the firmware file attach box. Then, press the `Begin Flashing` button. The WiFi will disconnect before the update status reaches 100%, and this is absolutely normal. 

__Step 5:__ Enter the `ExpressLRS` menu again, and verify that the firmware version matches the one that you built. If not, repeat Steps 1-4. 

__Step 6:__ Enable the WiFi once more with the `Enable WIFI option` and connect to it. Under `Binding Phrase` on the web page, type in the binding phrase you would like to use. In our case, we used `Dylan1` for Dylan 1 and `Dylan2` for Dylan 2. **It is important that the transmitter and receiver's binding phrases match**. Press the `Save Changes` button and the receiver will reboot. While still in the `ExpressLRS` menu, toggle the `Model Match` option to `ON`.

### Part 4: Connection Check 
__Step 1:__ Plug your drone to battery and turn on the radio controller.

__Step 2:__ Press the `SYS` key on your Radio (Older radios with only one Menu key will need to long-press the `Menu` key)

__Step 3:__ Select `ExpressLRS` from the tools menu and press enter to load it.

__Step 4:__ A `C` in the top right corner should be visible indicating the transmitter and receiver are connected and communicating. Additionally, the reciever will be solid green if a connection is made.
- If there is no connection, ensure that the binding phrase for the controller and transmitter are the same. Additionally, ensure `Model Match` is enabled on both devices with the same ID. 

![Controller](https://www.expresslrs.org/assets/images/tx-internalLuaCheck.jpg)
### Hardware Required
- 1x RadioMaster Controller (know the model name)
- 1x Assembled drone with a receiver installed
- 1x USB-C to USB-A or USB-C to USB-C depending on the needs of your computer

### Software Required
Please install the latest version of all of the following software:
- [EdgeTX Buddy](https://buddy.edgetx.org/), this is just a link (no need to download)
    - To update the radio to the latest version of EdgeTX, the operating system on our radios
- [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases)
    - To update the ELRS transmitter and receiver to the latest version of the ELRS protocol
    - Be sure to download the version that matches your computer (`.exe` for Windows, `.dmg` for Mac)

### Part 1: Updating the Controller Software

__Step 1:__ Open EdgeTX Buddy. Keeping the radio controller turned off, plug in the USB-C cable into the top port.

__Step 2:__ Select the latest firmware version and then under the radio model, select your radio controller model. Press the `Flash via USB` button to start the updating process.

> [!NOTE]   
> Check which firmware version is in your radio controller and write it down to [check for compatibility](https://www.expresslrs.org/quick-start/binding/#compatibility-check). Refer to [radio controller firmware](https://www.expresslrs.org/quick-start/transmitters/firmware-version/) and [receiver firmware](https://www.expresslrs.org/quick-start/receivers/firmware-version/) version documentation to check.

__Step 3:__ On the second page, click on `Add new device` and wait for the connection selection pop up. Unplug and replug the USB to your controller to see which device to select. In this example, `STM32 BOOTLOADER` was the radio controller. This may not always be the case however. ![alt text](controller-software3.png)
- If the device does not pop up in the list, there may be a driver issue. If possible, please try to flash using another computer or browser.

__Step 4:__ Click `Start flashing` and wait for the updating process to finish. After the process is complete, unplug the radio from the computer.

### Part 2: Updating the Drone Receiver ELRS

I strongly recommend referencing this guide: https://www.expresslrs.org/software/updating/wifi-updating/

__Step 1:__ Open [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases). Select the latest firmware version under the `Releases` drop-down. Next, under the `Target` section, in the `Device category` drop-down select `Happymodel 2.4 GHz`, and in `Device`, select `HappyModel EP1/EP2 2.4GHz RX`. In `Flashing Method`, choose `WIFI`. Configure `Device options` as shown in the image below. Under `Flashing Options`, press the `BUILD` button and the building will commence. 

> [!NOTE]   
> The binding phrase in the image is `Dylan2` however any binding phrase works. This procedure works for any drone, not just Dylan. If you choose a different binding phrase, be sure to keep note of what it is. 

<img width="1359" alt="Screenshot 2023-12-14 at 11 47 06" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/b301cbb2-5b1e-4ce8-81eb-0f3a9e4e7bd1">

<img width="1111" alt="Screenshot 2023-12-14 at 11 51 00" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/b7a6751e-601d-42e7-adef-7980ead5bbba">

__Step 2:__ After the build is complete, a finder or file explorer window will pop-up with the resulting firmware.bin file. Keep this tab open.

<img width="1138" alt="Screenshot 2023-12-14 at 11 52 10" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/5c64923c-d7c9-4743-b77b-54492822775a">

__Step 3:__ Plug in the battery to the drone, and wait for the lights on the receiver to start blinking rapidly. This should occur after approximately one minute, meaning the receiver is now in WiFi mode. With your computer, connect to the receiver's wifi network called `ExpressLRS RX` with network password `expresslrs`.

__Step 4:__ Once the connection is successful, a webpage will popup. If the webpage does not popup, go to your web browser and enter `10.0.0.1` in the browser address. Select the `update` menu and drag the file into the firmware file attach box. Then, press the `Begin Flashing` button. The WiFi will disconnect before the update status reaches 100%, this is normal. 

__Step 5:__ Unplug the battery and then plug it back in, waiting another minute to connect to the receiver once more. Once connected, verify that the firmware version matches the one that was just flashed on it. If not, repeat Steps 1-4. Under `Binding Phrase`, type in the binding phrase you would like to use. In our case, we used `Dylan1` for Dylan 1 and `Dylan2` for Dylan 2. Also enable `Model Match`. Press the `Save Changes` button and the receiver will reboot. You can now disconnect power, and the receiver updating and configuration is now complete. 

### Part 3: Updating the Controller Transmitter ELRS

I strongly recommend referencing this guide: https://www.expresslrs.org/quick-start/transmitters/rm-internal/

This is similar to the steps above for the ELRS receiver configuration. 

__Step 1:__ Open [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases). Select the latest firmware version under the `Releases` drop-down. Next, under the `Target` section, in the `Device category` drop-down select `RadioMaster 2.4 GHz`, and in `Device`, select the corresponding model (ex. `RadioMaster Boxer Internal 2.4GHz TX`). In `Flashing Method`, choose `WIFI`. Under `Flashing Options`, press the `BUILD` button and the building will commence. Do not change any device options, they should follow the same configuration settings as the Drone Receiver from the last part.

<img width="1373" alt="Screenshot 2023-12-14 at 12 06 41" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/4a424e04-78b0-4ba0-b6e0-183b36dd6775">

__Step 2:__ After the build is complete, a finder or file explorer window will pop-up with the resulting firmware.bin file. Keep this tab open.

__Step 3:__ Turn on the controller by holding down the power button for a few seconds. Then, press the `SYS` button on the controller and select the first item in the menu by pressing on the scroll wheel. It should contain something along the lines of `ExpressLRS`. Once in the menu, scroll down to the `Enable WIFI option`. With your computer, connect to the transmitters's wifi network called `ExpressLRS TX` using network password `expresslrs`.

__Step 4:__ Once the connection is successful, a webpage will popup. If the webpage does not popup, go to your web browser and enter `10.0.0.1` in the browser address. Select the `update` menu and drag the file into the firmware file attach box. Then, press the `Begin Flashing` button. The WiFi will disconnect before the update status reaches 100%, and this is absolutely normal. 

__Step 5:__ Enter the `ExpressLRS` menu again, and verify that the firmware version matches the one that you built. If not, repeat Steps 1-4. 

__Step 6:__ Enable the WiFi once more with the `Enable WIFI option` and connect to it. Under `Binding Phrase` on the web page, type in the binding phrase you would like to use. In our case, we used `Dylan1` for Dylan 1 and `Dylan2` for Dylan 2. **It is important that the transmitter and receiver's binding phrases match**. Press the `Save Changes` button and the receiver will reboot. While still in the `ExpressLRS` menu, toggle the `Model Match` option to `ON`.

### Part 4: Connection Check 
__Step 1:__ Plug your drone to battery and turn on the radio controller.

__Step 2:__ Press the `SYS` key on your Radio (Older radios with only one Menu key will need to long-press the `Menu` key)

__Step 3:__ Select `ExpressLRS` from the tools menu and press enter to load it.

__Step 4:__ A `C` in the top right corner should be visible indicating the transmitter and receiver are connected and communicating. Additionally, the reciever will be solid green if a connection is made.
- If there is no connection, ensure that the binding phrase for the controller and transmitter are the same. Additionally, ensure `Model Match` is enabled on both devices with the same ID. 

![Controller](https://www.expresslrs.org/assets/images/tx-internalLuaCheck.jpg)
![alt text](image.png)
