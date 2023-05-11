
The DCMC2 has several connectors internally and externally, these are all documented in this section.

### Pluggable 12 pin Screw Terminal Connector

This connector is used to supply power to the DCMC2, and is where the voltage sense, current shunts, and dry contacts get connected.

The figure below shows the connections to the DCM2 in a typical setup:

[[https://github.com/hwstar/esp32-dc-monitor-controller/blob/main/assets/Wiring Diagram.png]]




Warning: The DCMC2 current and voltage sense channels are not isolated from each other, and share a ground with the power source. All of the voltage sense and current sense inputs *MUST* be referenced to the same ground as power supply ground. 


### NTC Thermistor Connectors

The NTC Thermistor Connectors are 3 pin JST XH series connectors. Thermistors have 2 wires. The pinout is:

|Pin|Wire Color|Signal|
|---|------------|---------------------------------|
|1|Yellow|Thermistor|
|2|Black|Thermistor (Ground)|
|3|Red|3.3V|

Note: The 3.3V connection is not used for thermistor applications.

### Internal I2C Connector

The internal I2C connector is a 4 pin JST XH Series connector. This connector may be used to add any I2C device which doesn't conflict with the INA226 current monitor addresses of 0x40 and 0x41. The modules should be powered from the 3.3V supplied by the connector. The ESP32 could be damaged by I2C devices on external power supplies with pullups to 5 volts. The pinout is:

|Pin|Signal|
|---|-------------------------------------|
|1|Ground|
|2|SDA|
|3|SCL|
|4|3.3V|

### Serial Data Connector

The internal serial data connector is a 6 pin berg style strip header. This connector is used to upload initial firmware to the DCMC2. The signal levels on this connector are 3.3V. When programming DCMC2 firmware, be sure to use a 3.3V serial adapter. 5V serial adapters could damage the ESP32. The pinout is:

|Pin|Signal|
|---|-------------------------------------|
|1|Ground|
|2|No Connection|
|3|No Connection|
|4|ESP32 TXD (Serial Adapter RXD)|
|5|ESP32 RXD (Serial Adapter TXD)|
|6|No Connection|
