# Flashing the Firmware

If you have a new T-Wach 2020 (favorably V2) the first thing you need to do to get started with the firmware is to get it flashed onto the watch. If you later want to update the watch with a newer version of the firmware, the process will be the same.

Here we want to present two ways to flash the firmware on the watch: The Espressif Flash Download Tool (only available on Windows) and using PlatformIO on Visual Studio Code.

## Espressif Flash Download Tool

Download the **Flash Download Tools** from https://www.espressif.com/en/support/download/other-tools
You'll also need the compiled firmware, so download *firmware.bin* from our releases: https://github.com/KL-Psychological-Methodology/ESM-Firmware-for-T-Watch-2020-V2/releases/tag/v1.0.0

Start the **Flash Download Tools** and select *ESP32* as *chip Type*, then click *OK*. On the next screen you can leave most of the settings as they are. Click the three dots at one of the list entries and navigate to the *firmware.bin* you downloaded. Enter *0x10000* in the field to the right, after the @. With the device not connected to the computer klick on the *COM* dropdown menu in the bottom right. Most likely the list will be empty. Connect the device to the computer via a USB-cable, and click that dropdown menu again. You should see a new option, select it. Click start on the bottom right, and wait for the status indicator to say *FINISH*. After that you may need to disconnect the watch and remove then reinsert its battery. If everything went right the watch should display some text complainind about a missing SD card. The next step is then to configure the watch.

## PlatformIO

-- in progress --