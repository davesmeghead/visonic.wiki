# Using Wemos D1 R2 (and you can trigger the Siren)
In this guide I'll walk you through most of the required steps to use a Wemos D1 R2 between a PowerMax/PowerMaster and Home Assisant.
This guide also supports the optional use of ESPHome to trigger the siren using a relay with a connection to a wired sensor input on your panel.

This guide helps to set up a Wemos D1 R2 so that you can:
- use the visonic integration with your alarm panel
- setup ESPHome to trigger your alarm panel siren from within Home Assistant.
- if you're brave and confident, use other sensors with ESPHome

I'll use Windows 10 with an internet connection in this guide.
<br>
<hr>

**Disclaimer**:
_I'm not responsible for bricked devices, dead alarms or short circuits.

_- You are choosing to make these modifications, please don't point the finger at me for messing up your device.

_- Your Visonic-warranty will (possibly) be void if you tamper with any part of your device / software._

<hr>
<br>
The guide contains the following subjects:

- Hardware
- Setting up the Windows PC
- Installing ESPHome to the Wemos
- Configuration for Home Assistant
- Installing the Wemos in to the Visonic panel

## Hardware
You'll need:
- A Visonic PowerMax/PowerMaster Alarm Panel (obviously)
- A Wemos D1 R2 or a clone [like this from Amazon](https://www.amazon.co.uk/gp/product/B07J2QKNHB/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1) This is what I've bought and it works but this is not a recommendation.
- A power lead for the Wemos D1 R2 (5.5mm x 2.1mm DC Male Barrel Socket Jack Plug with Wire)
- Wires, how many depends on what you want to do !
- Optionally, 5v DC Relay - single or dual.  If you get a relay module with a jumper for the opto-isolator, remove the jumper.
- Optionally, 2.2k ohm resistors (either 2 or 4)


I chose the Wemos D1 R2 because it:
- Is fully supported by ESPHome
- Has Wifi onboard
- Has Serial UART onboard (for the RS232 panel connection)
- Has a DC supply voltage of between 9v DC and 14v DC so it can be powered from the internal panel 12v DC.
- Has digital I/O pins to control the relays
- Is relativelly cheap (less than 10 US Dollars) and it just works

## Setting up the Windows PC

This section takes you through setting up your Windows 10 PC to be able to install the ESPHome software on to the Wemos

You should at least scan read this [Installing and using ESPHome](https://esphome.io/guides/getting_started_command_line.html)

First of all a bit of a warning, do not power the Wemos from both USB and the power connector at the same time, this will break the Wemos. Use either one or the other.

Connect a USB cable between the Wemos and a USB port on your PC (for power and data).
    I initially tried a USB Hub but it didn't like it so I plugged it to a USB port directly on the PC Motherboard and got the familiar "new device found" audio from the PC speakers.

You will need to install a driver for your computer to recognize the on-board CH340G USB to serial converter.
In "Device Manager" on Windows 10, go to "Ports (COM & LPT)"
    On my PC it displayed as "USB-SERIAL CH340 (COM5)"
    Right click on it and install (or update) drivers. 
    My PC found the driver on the internet automatically.
    If that doesn't work, try uninstall device first and then install.

Read [this](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all) for more information.

This is what the device manager entry looks like on my PC

[[images/device_manager_ports.png]]


## Installing ESPHome to the Wemos

### Installing Python 3 on your PC

Install python3 to your Windows PC (if you don't already have it)
On Windows 10 it is part of the windows 10 Store and it's free
- Look at your list of applications, find and run Microsoft Store
- Within Microsoft Store, search for and install python3.x  (I use 3.8)

Or you can download it from [here](https://www.python.org/downloads/windows)

### Getting the 4 files you need
You need these 4 files in the same directory on your PC

[[images/four_pc_files.png]]

You get stream_server.cpp and stream_server.h [here](https://gist.github.com/oxan/4a1a36e12ebed13d31d7ed136b104959)
You do not need to copy module.yaml

This is the content of secrets.yaml
```
wifi_ssid: "The SSID of your home network wifi"
wifi_password: "The Password for your home network wifi"
network_ip: 192.168.0.22
network_mask: 255.255.255.0
network_gateway: 192.168.0.1
panel_baud_rate: 9600
device_password: "123456789"
```

This is the content of visonic.yaml
```
esphome:
  name: visonic_interface
  platform: ESP8266
  board: d1_mini
  includes:
    - stream_server.h
    - stream_server.cpp

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  reboot_timeout: 1800s               # ESPHome website says that it can have problems with this
  power_save_mode: none
  
  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "VisonicAlarmHotspot"
    password: !secret wifi_password
    ap_timeout: 600s
    manual_ip:
      static_ip: !secret network_ip
      gateway: !secret network_gateway
      subnet: !secret network_mask

  manual_ip:
    static_ip: !secret network_ip
    gateway: !secret network_gateway
    subnet: !secret network_mask

captive_portal:

logger:
  baud_rate: 0   # disables logging to the serial UART (as we are using it for other things)
  
# Enable Home Assistant API
api:
  password: !secret device_password
  services:
    - service: trigger_siren1
      then:
        - switch.turn_on: relay1
        - delay: 5s
        - switch.turn_off: relay1
    - service: trigger_siren2
      then:
        - switch.turn_on: relay2
        - delay: 5s
        - switch.turn_off: relay2
    - service: blink
      then:
        - switch.turn_on: blinky
        - delay: 5s
        - switch.turn_off: blinky

ota:
  password: !secret device_password

switch:
  - platform: gpio
    name: "visonic_interface_relay_trigger1"
    pin:
       number: 12
       inverted: True
       mode: OUTPUT_OPEN_DRAIN
    id: relay1
  - platform: gpio
    name: "visonic_interface_relay_trigger2"
    pin:
       number: 13
       inverted: True
       mode: OUTPUT_OPEN_DRAIN
    id: relay2
  - platform: gpio
    name: "visonic_interface_on_board_led"
    pin:
       number: D4
       inverted: True
       mode: OUTPUT
    id: blinky

uart:
  id: uart_bus
  baud_rate: !secret panel_baud_rate
  tx_pin: 1
  rx_pin: 3
  stop_bits: 1
  data_bits: 8
  parity: NONE

custom_component:
  - lambda: |-
      auto stream_server = new StreamServerComponent(id(uart_bus));
      stream_server->set_port(10077);
      return {stream_server};
```

### Updating the configuration for your local network

Change secrets.yaml for your local network and wifi setup
```
wifi_ssid: "MyWifiNetworkName"
wifi_password: "MyWifiPassword"
network_ip: 192.168.0.22         # A valid static IP address for your home network. Make sure that your router cannot allocate this as part of its DHCP or add it to the DHCP Reservations list for the Wemos MAC Address.
network_mask: 255.255.255.0      # The network mask to use (probably best to leave this as it is)
network_gateway: 192.168.0.1     # The gateway IP address (if you don't know then set it to your broadband routers IP address)
panel_baud_rate: 9600            # The baud rate of the serial port on the alarm panel. As per the wiki, see note 1.
device_password: "123456789"     # This is the password for the ESPHome API, please change it. You need this when you setup ESPHome in Home Assistant
```

Note 1
My alarm uses baud 9600, but check the [Wiki](https://github.com/davesmeghead/visonic/wiki#rs232-and-the-baud-rate) if you're unsure as it depends on panel type.

### Installing ESPHome
This part of the setup uses the 4 files to install ESPHome on to your Wemos.

Open a DOS command prompt (or windows powershell) and change directory (cd) to the directory with the 4 files.

This command will download and install the ESPHome python library to your PC
```
    pip install esphome
```
This command will install ESPHome to your Wemos (using the visonic configuration file)
```    
    python -m esphome .\visonic.yaml run
```

The first time you run this it should install to the Wemos using the COM port of the PC over the USB cable to the Wemos.  On mine it automatically found the Wemos on COM5 so I did not need to set the COM port in any ESPHome settingsor on the command line.

You get a debug log output in the DOS Window so you can see what is happening and if there are any errors.

You can ctrl-break this and it stops the debug output but the Wemos continues working OK.

After the first time using the USB cable connection I could not get it to update again, it gave me loads of errors.

I found it best to use OTA "Over The Air" updates so leave the USB cable in the WEMOS but only for power. 
- Remove it from your PC and plug it in to a 5v DC supply from a mains / USB power adaptor.
- Whenever you type ```python -m esphome .\visonic.yaml run``` again, it will perform OTA updates as it has a fixed static IP address and the password set

So now you have a Wemos with the ESPHome software installed on it using my visonic.yaml configuration.

As we have enabled OTA updates, you can in future leave the Wemos in your panel connected to Wifi and update the ESPHome on it should you wish to.

## Configuration for Home Assistant
I suggest that you start by installing the ESPHome integration in to Home Assistant first.
You can do the first part on your desk, the Wemos doesn't need to be installed in your panel yet.

Add the ESPHome integration to Home Assistant
- Use the IP address "network_ip" that you put in your secrets.yaml
- Leave the port set to 6053
- Use the password "device_password" that you put in your secrets.yaml
- This should create 3 switches and 2 services in Home Assistant

One of the switches is called: 'switch.visonic_interface_on_board_led'
Set this up as a switch in your frontend and turn it on and off.  This should turn a blue LED on and off, located on the Wemos board.

If this doesn't work then don't go any further until it works.

The 2 services will trigger the relay, wait 5 seconds and release the relay. This should be enough to trigger the connected zone in the panel.
I created 2 relays as you may with to connect to both wired zones in your panel.  This means that you could have 1 zone set to 24-Hour-Alarm that sets the siren going any time it is triggered and the other that is only triggers the siren when the panel is armed (home or away).

If you have the relays, you can then connect these to your Wemos.  
In Home Assistant, use the 2 switches called 'switch.visonic_interface_relay_trigger1' and 'switch.visonic_interface_relay_trigger2'
Use pins D6 for Switch 1 and D7 for Switch 2 (D6 and D7 are the labels on the Wemos clone board I have).


## Installing the Wemos in to the Visonic panel
Find a DC power supply inside your panel that you can use, do not use the power from the PC/IP or PRG/PPA connector where the RX and TX connections are made.
This varies by panel type but it's best to look for a 12v DC supply.  On my panel (PowerMax Pro PART) it was easy, the wired panel connector block provides a 12v DC supply.

Wire it inside your panel like [this](https://github.com/cjcharles0/SmartThings/blob/master/VisonicAlarm/AlarmCircuitry/AlarmTriggerConnections.jpg) however I had to use pins D6 and D7 for the relays. I'm not sure about this but I think that there is confusion over the labelling of some of the Wemos clone boards with slightly different pinouts and board labelling.

If you get a relay module with a jumper for the opto-isolator, remove the jumper.

If you buy an alarm that has the logic inverted then change visonic.yaml and comment/delete the lines ```inverted: True``` for the 2 relay switches.  Reflash the Wemos (remember it can be done Over The Air).

Relays do not last long if they are energised all of the time and to trigger them you have to remove the voltage so you need to work out the logic for the relays that you purchase.  For mine I needed to set inverted to True.
You should use the Normally Closed (marked a NC on some relay boards) contacts on the relay to connect to the panel zone. 

Assuming that the blue LED turns on and off, proceed to install the visonic integration
- Install the custom integration "Visonic"
- Add the visonic integration and use Ethernet as the connection type.
    - Use the IP address "network_ip" that you put in your secrets.yaml
    - Use port 10077  (this is set at the bottom of visonic.yaml if you want to change it but then rebuild the ESPHome install to the Wemos)
    - This should create the alarm panel

### Alarm Panel Pin layout

Picture of the Visonic PowerMax Pro. As this needs 12v DC power, you only need to connect wires to TX and RX remember.
![Pin-layout](https://i.imgur.com/XSEZqqA.png) 

_Image credits: [viknet from domoticaforum.eu](https://www.domoticaforum.eu/viewtopic.php?f=68&t=7152&start=0)_

Notice where the cut out is in the black plastic wall of the connector, yours may be upside down in your panel.
Only connect the RX and TX wires to this connector as you get power elsewhere now and they share a common Ground.
