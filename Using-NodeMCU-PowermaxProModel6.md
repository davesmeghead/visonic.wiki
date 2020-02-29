# Using NodeMCU
In this guide, I'll walk you through most of the required steps, to use the NodeMCU as the middle-man between an PowerMax Pro, and Home Assisant. 

I'll use Linux, in this guide.
<br>
<hr>

**Disclaimer**:
_I'm not responsible for bricked devices, dead alarms, shorted circuits, or you getting kicked our of the apartment, because the alarm-buzzer was active for more than a week, while you where on vacation (Oh well, that was just for fun - but still...)._

_- You are choosing to make these modifications, and if you point the finger at me for messing up your device, I will laugh at you._

_- Your Visonic-warranty will (possible) be void if you tamper with any part of your device / software._

<hr>
<br>
The guide contains the following subjects:

 - Hardware
 - Visonic Pin-layout and proper wiring to NodeMCU
 - Firmware on NodeMCU
 - Setup esp-link
 - Configuration in Home Assistant
 - Tips and tricks

## Hardware
You'll need:
- A NodeMCU
- Four wires
- Visonic PowerMax Pro

**AliExpress**: [NoceMCU board v. 0.1](https://www.aliexpress.com/item/32549862093.html) 
Current Title of Product: _ESP8266 CH340G CH340 G NodeMcu V3 Lua Wireless WIFI Module Connector Development Board Based ESP-12E Micro USB Repalce CP2102_) - [Search Link](https://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20200214022938&origin=y&SearchText=nodemcu).

![image|349x247](https://i.imgur.com/0uU8tMX.png) 

## Pin layout

Picture of the Visonic PowerMax Pro (Mine is "Model type 6`)
![Pin-layout](https://i.imgur.com/XSEZqqA.png) 

_Image credits: [viknet from domoticaforum.eu](https://www.domoticaforum.eu/viewtopic.php?f=68&t=7152&start=0)_


|Visonic | Pin Type|
| -- | -- |
|   TP71 |  3.75V    |
| TP29| GND| 
|   TP35 |  TX  |
| TP33| RX |

So, connect the following PIN's, from the Visonic PowerMax Pro (_I've model type 6_) to your NodeMCU:

|Visonic | NodeMCU|
| -- | -- |
|   3.75V    |  3.3V|
| GND|  G |
| TX  | RX |
| RX | TX | 

![image|690x401](https://i.imgur.com/ZMDhQZE.png) 
![image|690x491](https://i.imgur.com/6q4qQ6Y.png) 

If you would like to make a permanent solution, where's a guide for **soldering** it to the mainboard:

|Visonic | NodeMCU|
| -- | -- |
|   TP71    |  3.3V|
| TP29 |  G |
| TP35 | RX |
| TP33 | TX |

![Soldering by @dmarofer on HA's Community](https://i.imgur.com/fZmdFJF.png)

## Firmware on esp-link
As speaking, esp-link recommend to use version `3.0.14`.

You can find the latest release [here](https://github.com/jeelabs/esp-link/releases/), and [3.0.14 here](https://github.com/jeelabs/esp-link/releases/tag/V3.0.14). A [direct download-link to the firmwarepackage version 3.0.14 is here](http://s3.voneicken.com/esp-link/esp-link-v3.0.14-g963ffbb.tgz).
![Firmware-package download-link](https://i.imgur.com/bVb9kBs.png)

You'll need a software, to flash the firmware. I recommend using [esptool](https://github.com/espressif/esptool), cause it's easy to use. If you prefer a GUI, take at look at [this page](https://github.com/spacehuhn/esp8266_deauther/wiki/Installation).

`esptool` can be installed via [pypip](https://packaging.python.org/tutorials/installing-packages/):
```
pip install esptool
```
_If you don't have Python installed on the machine, kindly [take a look at python.org](https://www.python.org/)_.

Flashing esp-link is easy with esptool, and you'll find all relevant information [here](https://github.com/jeelabs/esp-link/blob/75448fdeb93a8e91a3b05e2bfb4d9d1fab672c9b/FLASHING.md). If you're unsure about which Serial Port to choose, kindly look at the "[Serial Port](https://github.com/espressif/esptool#serial-port)"-page, from esptool's GitHub-page.

Before flashing the NodeMCU, you'll need to find the current flash-size, with:
`sudo esptool.py --port /dev/ttyUSB0 flash_id`

_Output:_
```
> sudo esptool.py --port /dev/ttyUSB0 flash_id
esptool.py v2.8
Serial port /dev/ttyUSB0
Connecting....
Detecting chip type... ESP8266
Chip is ESP8266EX
Features: WiFi
Crystal is 26MHz
MAC: rr:ee:mm:oo:vv:ed
Uploading stub...
Running stub...
Stub running...
Manufacturer: 1c
Device: 3016
Detected flash size: 4MB
Hard resetting via RTS pin..
```
You can also use the following image, as a reference:
![Source: github.com/spacehuhn/esp8266_deauthe](https://i.imgur.com/DY18yD6.png)
_Image credits: [spacehuhn/esp8266_deauthe > Wiki > Installation](https://github.com/spacehuhn/esp8266_deauther/wiki/Installation)

Now, extract the firmware package file, and `cd` to the extracted folder.

And now run the following command: 

```
sudo esptool.py --port /dev/ttyUSB0 --baud 230400 write_flash -fs 4MB -ff 80m \
0x00000 boot_v1.6.bin 0x1000 user1.bin \
0x3FC000 esp_init_data_default.bin 0x3FE000 blank.bin
```

_If it's reporting that boot_v1.* is missing, try correct it to the right version. If you can't find the four files in your folder, you properly downloaded the release from Github, instead of downloading the [firmwarepackage version 3.0.14](http://s3.voneicken.com/esp-link/esp-link-v3.0.14-g963ffbb.tgz) (If the link is down, check Github and see if you can spot a fresh one)

## Setup esp-link
You'll find a new hotspot, with esp-link. Connect to it, and setup Wifi.

Also, diable all pins, which aren't in use.
![image|690x485](https://i.imgur.com/evCQlxD.png) 

Go to `µC Console` and change baud to `9600` - Or, whatever needed.

_My alarm use baud 9600, but check the [GitHub Readme-file](https://github.com/davesmeghead/visonic#baud-rate), if you're unsecure:_

> #### Baud rate
> 
> Different panel firmware versions uses different baudrates. This needs to be set in either the Ethernet/RS232 connection or the USB/RS232 connection. I believe that these are: 17.133 and below - baudrate is 9600 18.XXX and above - baudrate is 38400

## Configuration to Home Assistant

You should now be able to see details on the µC Console-page:
![image|689x169](https://i.imgur.com/681WaNW.png) 

Adding Visonic to Home Assistant, can be done with the following configuration to `configuration.yaml`:
```
# Visonic PowerMax Pro
# Source: https://github.com/davesmeghead/visonic - Alarm
#*# *# #* #* *# *# #* #* *# *# #* #* 

visonic:
  device:
    type: ethernet
    host: !secret visonic_ip
    port: !secret visonic_port
  motion_off: 120
  language: 'EN'
  sync_time: 'yes'
  allow_remote_arm: 'yes'
  allow_remote_disarm: 'yes'
  exclude_x10: [1]
  force_numeric_keypad: 'yes'
#  force_standard: 'yes'
#  exclude_sensor: [2,3]
#  panellog_logentry_event: 'yes'
#  panellog_csv_add_title_row: 'yes'
#  panellog_xml_filename: 'panel_log.xml'
#  panellog_csv_filename: 'panel_log.csv'
#  panellog_complete_event: 'yes'
#  override_code: '1234'
#  download_code: '9876'
#  arm_without_usercode: 'yes'
```

Kindly note that i'm using [secrets](https://www.home-assistant.io/docs/configuration/secrets/). You can replace `!secret visonic_ip` with the IP if you like to do so...

For more questions related to setup on HA, kindly check the main [readme](https://github.com/davesmeghead/visonic/blob/master/README.md)-file.

## Tips, recommendations and other stuff

### Static IP / IP Reservation**
I highly recommend you to define a Static IP-address on the esp-link device, or even better, defining the IP in your DHCP service (On most normal ISP routers, it's called IP Reservation, or something like that).


### Connect to the Serial device, on a Linux client
If you're on Linux, and would like to connect to the serial output, it's fairly straight forward.

Add the device with socat, and define the path (don't forget to correct the IP):
```
sudo socat -d -d pty,link=/dev/ip1,raw,echo=0,waitslave tcp:192.168.1.123:23
```

And now connect a screen-session, to that path:
```
screen /dev/ip1 9600
```
Where `9600` is the baud-rate.

### Flashing permission-error
You may not have the right permission on your system, to begin with. Normally it's fairly to fix.

Try and Google your system name and something like ` /dev/ttyUSB0 permission`, if you're facing the problem.

After correcting the permissions (on some systems by adding your user to a specific group), it's required to log out, and back in, for the changes to take in place.