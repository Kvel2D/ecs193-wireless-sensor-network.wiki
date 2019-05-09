# need improvement. working now

### Node: Adafruit Feather 32u4 Radio with RFM69HCW Module
+ In this setup, we use three pinouts, 3V, GND, and port pin2 (SDA).
+ pinout 3V = 3.3V power supply
+ pinout GND = ground
+ port pin2 (SDA) = input data
### Sensor: Sparkfun wtrprf ds18b20
+ The sensor has three wires, red (power line), black (ground line), and white (data line).
+ Because the sensor uses the one-wire bus interface, a 4.7k (or little less than 4.7k) ohm resistor needs to be connected with the power line and data line so that the data line has an electric current. If the resistor is too high or low, the sensor will give -127.
+ The data line connects with all sensors. The order of sensors reading is base on the increment order of the sensor serial number, which can only be obtained by the software. 


