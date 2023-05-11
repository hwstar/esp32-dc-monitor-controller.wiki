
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

