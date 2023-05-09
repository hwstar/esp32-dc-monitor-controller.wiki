### Required Hardware ###

1. DCMC2 controller PCB removed from enclosure.
2. 10.8 to 30VDC power source which can supply 0.5 amps.
3. FTDI Cable (Or any 3.3V USB serial port adapter)

### Installation of ESPHome ###

#### Prerequisites ####

If you haven't already done so, solder the 2 pushbutton switches to the board. These must be installed prior to loading your customized firmware on the board. The 2 pushbutton switches are supplied in the kit.

Copy the secrets.sample.conf to secrets.conf. Modify secrets.conf to contain your WIFI login and password, and your access passwords for the DCMC2.

If ESPHome isn't already installed on your PC, you'll need to install it before proceeding with the next section.

https://esphome.io/guides/installing_esphome.html contains detailed instructions on how to install
ESPHome on your PC.

#### Compiling and Uploading the Firmware ####

There are 2 tact switches on the board which are only accessible with the front cover removed. One is labeled BOOT, and the other is labeled EN. To place the firmware in boot mode, connect the power supply to pins 1 and 2 using the following connection table:


Connect the serial cable to J301 (FTDI black wire is pin 1) using the following connection table:

|PIN| Signal|
|---|------------------------- |
| 1 | Ground |
| 2 | No connection |
| 3 | No Connection |
| 4 | RXD referenced to ESP32 |
| 5 | TXD referenced to ESP32 |
| 6 | No Connection |

Note: If you are not using an FTDI cable and are instead using a 3.3V serial cable with wire jumpers. Connect RXD from the adapter to pin 5, and TXD from the adapter to pin 4. Connect the ground to pin 1.

Attach the external 10.8-30VDC power supply to the 12 pin pluggable connector. Use the following table to make the connections:

|PIN| Signal|
|---|------------------------- |
| 1 | Positive 10.8-30VDC |
| 2 | Ground |

Caution: Polarity is important!

Pin 1 is the left most pin on the 12 pin pluggable connector with the DCMC2 12 pin header oriented towards you. You can also refer to the label on the plastic case.

Power up the board. Press the EN switch and BOOT switch. While keeping the EN switch depressed, release the BOOT switch. One second later, release the EN switch, then release the BOOT switch. 

The board is now ready to accept firmware upload via the serial cable.

To compile the firmware run the following command in the top level repository directory:

```
esphome run esp32-dc-monitor.yaml
```

You should then see something like:

```
.
.
.
========================= [SUCCESS] Took 18.63 seconds =========================
INFO Successfully compiled program.
Found multiple options, please choose one:
  [1] /dev/ttyUSB0 (FT232R USB UART - FT232R USB UART)
  [2] Over The Air (esp32-dc-monitor.local)

```

When prompted for upload options, choose option 1.

Once the firmware completes loading. Press the EN button to reboot. The display should now show status.

Access your Router's DHCP server to get the IP address of the DCMC2.

Once your firmware is loaded and running correctly, you can also do Over-The-Air Firmware updates from this point forward.

At this point, check Home Assistant to see if the DCMC2 shows up as a new device.
