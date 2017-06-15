You can build your own XCSensor device with ready made Arduino modules. 

## Micro Controller
You can go for the Teensy LC or the STM32F103C8 blue pill (stm32duino.com). The Teensy LC is easier to set up. The STM32 is much cheaper but you will need extra hardware to program the bootloader. For a single build, the Teensy is recommended.

## Sensors
Not all sensors are required, XCSensors can be configured to your requirements

### Flight sensors:
One option is to go for the GY-86, also known as the 10DOF. It consist of
MS5611   - Ultra sensitive pressure sensor
HMC5883L - Magnetic gyroscope (not used by XCSensors)
MPU6050  - 6 axis accelerometer.

The module connects to the I2C bus of the MCU.
Teensy LC: Connect pin 18 to SDA and pin 19 to the SCL connector of the module.
STM32F103C8: Connect pin PB7 to SDA and pin PB8 to the SCL connector of the module.

Change Config.h to enable the Vario and accelerometer

### Second Vario
A second pressure sensor will provide exstra stable readings. For this, you can use the GY-63 module. To prevent conflict with the I2C address, connect the CSB connector to VCC.

The module connects to the I2C bus of the MCU.
Teensy LC: Connect pin 18 to SDA and pin 19 to the SCL connector of the module.
STM32F103C8: Connect pin PB7 to SDA and pin PB8 to the SCL connector of the module.

### Humidity Sensor
The DHT 11 is a good option here. DHT 22 support will be implemented in the future.

Connecting the DHT signal output:
Teensy LC: pin 17
STM32F103C8: pin PB1

to be continued...
## Piezo Buzzer

## Bluetooth

HC-05 (GW-040)

## Wifi
ESP8266 
 
 
