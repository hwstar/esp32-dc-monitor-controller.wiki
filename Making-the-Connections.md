
The DCMC2 has several connectors interally and externally, these are all documented in this section.

### Pluggable 12 pin Screw Terminal Connector

This connector is used to supply power to the DCMC2, and is where the voltage sense, current shunts, and dry contacts get connected.

The picture below shows the connections to the DCM2 in a typical setup:

[insert picture here]

Warning: The DCMC2 current and voltage sense inputs are not isolated from each other. All of the voltage sense and current sense inputs *MUST* be referenced to the same ground as power supply ground. 

If your system has separate grounds for each channel to be monitored, you'll need another DCMC2 and isolated power source referenced to each separate ground in order to ensure proper isolation. In this use case, only one voltage and current monitoring channel can be used on each DCMC2. The 10.8-30VDC power source cannot be shared in such systems. Connecting different grounds together which are meant to be separate from one another can lead to all sorts of problems and in some cases may result in fire or property damage.

#### Pinout



