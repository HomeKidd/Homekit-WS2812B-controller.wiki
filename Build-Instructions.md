### SOFTWARE PREPARATION
We have to install esptool.py on our Mac in order to be able to flash our ESP module. To work with esptool.py, you’ll need either Python 2.7, Python 3.4 or a newer Python installation on your system. We recommend using the latest Python version, so go to [Python’s website](https://www.python.org) and install it in your computer.

With Python installed, open a Terminal window and install the latest stable esptool.py release with pip:

```shell
pip install esptool
```
Note: with some Python installations that command may not work and you’ll receive an error. If that’s the case, try to install esptool.py with:


```shell
pip3 install esptool
python -m pip install esptool
pip2 install esptool
```
After installing, you will have esptool.py installed into the default Python executables directory and you should be able to run it with the command esptool.py. In your Terminal window, run the following command:

```shell
esptool.py
```
With esptool.py installed on your computer, you can easily flash your ESP8266 board with the firmware.

### Bin Files

At first you need to download two bin files rboot.bin and blank_config.bin. The rboot.bin contains the bootloader for the ESP8266 and the blank_config.bin in just a blank config file. Now connect your device to your FTDI adapter in flash-mode.

### Putting Device Into Flash Mode

To enable ESP8266 firmware flashing GPIO0 pin must be pulled low (aka. GND) before the device is booting. Conversely, for a normal boot, GPIO0 must be pulled high or floating. Start in FLASH MODE

Go to the directory you made where you put the previously downloaded rboot.bin  blank_config.bin files (e.g Downloads)

Open the Terminal app. Click the Finder icon in your dock. Click Go. Click Utilities. Double-click Terminal. Change to the downloads directory.


```shell
cd downloads
```

Use esptool.py to flash it in your device. First, erase flash:

```shell
esptool.py erase_flash
```

Normally, your ESPPort will be something like /dev/cu.usbserial-`xxxxxx`. Then, set your device in flash-mode again, and flash the new firmware:

```shell
esptool.py -p /dev/cu.usbserial-xxxxxx --baud 115200 write_flash -fs 4M -fm dio -ff 40m 0x0000 rboot.bin 0x1000 blank_config.bin
```

```shell
cd downloads
```