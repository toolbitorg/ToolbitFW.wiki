Welcome to the ToolbitFW wiki!

To do list
* Verify over current protection



How to flash firmware
* Only windows is verified
* Put flashtools that are 454hex2dfu.exe, dfu-util.exe and dll to folder included in PATH
* A target device should use winusb driver in DFU mode. If not, please change it by zadig (https://zadig.akeo.ie/)
* execute the following commands:
* `454hex2dfu.exe firmware.hex firmware.dfu`
* `dfu-util.exe -d 1209:2002 -D firmware.dfu`


https://zadig.akeo.ie/