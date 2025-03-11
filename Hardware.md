# DS18B20 Temperature Sensors

09-MAR-2025
Serial Numbers:
* 3C13E381F66D (Raum) 
* 3C1E0457CBD0 (Zulauf)
* 3C610457DB22 (Ablauf)


https://docs.arduino.cc/learn/communication/one-wire/

> Each 1-Wire device contains a unique 64-bit 'ROM' address, consisting of an 8-bit family code, a 48-bit serial number, and an 8-bit CRC. The CRC is used to verify the integrity of the data. For example, the sample code, below, checks if the device being addressed is a DS18S20 temperature sensor by checking for its family code, 0x10. To use the sample code with the newer DS18B20 sensor, you would check for a family code of 0x28, instead, and for the DS1822 you would check for 0x22.

MQTT Log message example at startup of a fully equipped thermostat: 
```
Thermostat started, 3 sensors ,3C13E381F66D/28 ,3C1E0457CBD0/28 ,3C610457DB22/28
```

(Family Code is at the end, CRC is omitted) 

![grafik](https://github.com/user-attachments/assets/1cd8bed9-d665-4ecc-8abf-0d97943bf3f3)

(from https://www.analog.com/media/en/technical-documentation/data-sheets/ds18b20.pdf)
