## GPIO Pin Reference

|GPIO #|Direction|Description|
|------|----------|------------------------------------------------------|
|0|In|Boot Switch|
|13|Out|Relay Coil K101|
|14|Out|Relay Coil K102|
|21|Bi|I2C SDA|
|22|Out|I2C CLK|
|32|In|Channel 0 INA226 Alert|
|33|In|Channel 1 INA226 Alert|
|34|Analog|Thermistor on J102|
|35|Analog|Thermistor on J103|

### Boot Switch
GPIO0 is connected to the boot switch. It will go low when the boot switch is pressed.

### Relay Coil K101
GPIO13 is connected to the the relay coil of K101 through a MOSFET driver. To turn on the relay, output a 1 to GPIO13.

### Relay Coil K102
GPIO14 is connected to the the relay coil of K102 through a MOSFET driver. To turn on the relay, output a 1 to GPIO14.

### SDA
GPIO21 is the I2C Serial Data pin. This pin should be set as SDA YAML file during initialization.  

### SCL
GPIO22 is the I2C Serial Clock pin. This pin should be set as SCL YAML file during initialization.  

### Channel 0 INA226 Alert
GPIO32 is connected to the INA226 alert pin on channel 0 and a pullup resitor. This could be used to trigger on a specific register value reaching a limit. This pin is active low. See the INA226 datasheet for details.

### Channel 1 INA226 Alert
GPIO33 is connected to the INA226 alert pin on channel 1 and a pullup resistor. This could be used to trigger on a specific register value reaching a limit. This pin is active low. See the INA226 datasheet for details.

### Thermistor on J102
GPIO34 is connected to the thermistor on J102. This pin should be set as an analog input in the YAML file.

### Thermistor on J103
GPIO35 is connected to the thermistor on J103. This pin should be set as an analog input in the YAML file.




