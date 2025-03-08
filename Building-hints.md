# IDEs

## Arduino

* built with IDE 2.x.y

### Retrieve path for binary

Sample Output of build process

```
home/martin/.arduino15/packages/esp32/tools/esp-x32/2405/bin/xtensa-esp32-elf-size -A /home/martin/.cache/arduino/sketches/4E382C76DB4353F56EC37A4347C2B97E/MQTT_DS18B20.ino.elf
Sketch uses 953412 bytes (72%) of program storage space. Maximum is 1310720 bytes.
Global variables use 46652 bytes (14%) of dynamic memory, leaving 281028 bytes for local variables. Maximum is 327680 bytes.
```
Path is ```~/-cache/arduino/<some long UUID>```

Binary is preserved there...

### Upload

```
"/home/martin/.arduino15/packages/esp32/tools/esptool_py/4.9.dev3/esptool" --chip esp32s2 --port "/dev/ttyACM0" --baud 921600  --before default_reset --after hard_reset write_flash  -z --flash_mode keep --flash_freq keep --flash_size keep 0x1000 "/home/martin/.cache/arduino/sketches/4E382C76DB4353F56EC37A4347C2B97E/MQTT_DS18B20.ino.bootloader.bin" 0x8000 "/home/martin/.cache/arduino/sketches/4E382C76DB4353F56EC37A4347C2B97E/MQTT_DS18B20.ino.partitions.bin" 0xe000 "/home/martin/.arduino15/packages/esp32/hardware/esp32/3.1.1/tools/partitions/boot_app0.bin" 0x10000 "/home/martin/.cache/arduino/sketches/4E382C76DB4353F56EC37A4347C2B97E/MQTT_DS18B20.ino.bin" 
esptool.py v4.8.1
Serial port /dev/ttyACM0
Connecting...
Chip is ESP32-S2FNR2 (revision v0.0)
```

## Find device 
```
oot@pve:~# udevadm info /dev/ttyACM0
P: /devices/pci0000:00/0000:00:14.0/usb1/1-2/1-2:1.0/tty/ttyACM0
M: ttyACM0
R: 0
U: tty
D: c 166:0
N: ttyACM0
L: 0
S: serial/by-id/usb-WEMOS.CC_LOLIN-S2-MINI_0-if00
S: serial/by-path/pci-0000:00:14.0-usb-0:2:1.0
E: DEVPATH=/devices/pci0000:00/0000:00:14.0/usb1/1-2/1-2:1.0/tty/ttyACM0
E: DEVNAME=/dev/ttyACM0
E: MAJOR=166
E: MINOR=0
E: SUBSYSTEM=tty
E: USEC_INITIALIZED=3182271377088
E: ID_BUS=usb
E: ID_MODEL=LOLIN-S2-MINI
E: ID_MODEL_ENC=LOLIN-S2-MINI
...
```
### Serial diagnostics/logging 

Connect to USB port of S2Mini then ...

```
martin@DebianTest:~$ sudo cu -s 9600 -l /dev/ttyACM0
Connected.
*** SETUP ***
INFO: MqttName thermostat
INFO: Debug 0
Client thermostat Connecting to Wi-Fi...Hilgenloh13
Locating devices...Found 3 devices.
Found device 0 with address: 3C1E0457CBD0 
Found device 1 with address: 3C610457DB22 
Found device 2 with address: 3C13E381F66D 
 swap devices ....
1 <-> 2swapped
0 <-> 1swapped
3C13E381F66D 
3C1E0457CBD0 
3C610457DB22 
Connected to Wi-Fi -  Signal strength:-54
Connecting to MQTT...

martin@DebianTest:~$ sudo cu -s 9600 -l /dev/ttyACM0
Connected.
*** SETUP ***
INFO: MqttName thermostat
INFO: Debug 0
Client thermostat Connecting to Wi-Fi...Hilgenloh13
Locating devices...Found 3 devices.
Found device 0 with address: 3C1E0457CBD0 
Found device 1 with address: 3C610457DB22 
Found device 2 with address: 3C13E381F66D 
 swap devices ....
1 <-> 2swapped
0 <-> 1swapped
3C13E381F66D 
3C1E0457CBD0 
3C610457DB22 
Connected to Wi-Fi -  Signal strength:-54
Connecting to MQTT...martin@DebianTest:~$ sudo cu -s 9600 -l /dev/ttyACM0
Connected.
*** SETUP ***
INFO: MqttName thermostat
INFO: Debug 0
Client thermostat Connecting to Wi-Fi...Hilgenloh13
Locating devices...Found 3 devices.
Found device 0 with address: 3C1E0457CBD0 
Found device 1 with address: 3C610457DB22 
Found device 2 with address: 3C13E381F66D 
 swap devices ....
1 <-> 2swapped
0 <-> 1swapped
3C13E381F66D 
3C1E0457CBD0 
3C610457DB22 
Connected to Wi-Fi -  Signal strength:-54
Connecting to MQTT...martin@DebianTest:~$ sudo cu -s 9600 -l /dev/ttyACM0
Connected.
*** SETUP ***
INFO: MqttName thermostat
INFO: Debug 0
Client thermostat Connecting to Wi-Fi...Hilgenloh13
Locating devices...Found 3 devices.
Found device 0 with address: 3C1E0457CBD0 
Found device 1 with address: 3C610457DB22 
Found device 2 with address: 3C13E381F66D 
 swap devices ....
1 <-> 2swapped
0 <-> 1swapped
3C13E381F66D 
3C1E0457CBD0 
3C610457DB22 
Connected to Wi-Fi -  Signal strength:-54
Connecting to MQTT...martin@DebianTest:~$ sudo cu -s 9600 -l /dev/ttyACM0
Connected.
*** SETUP ***
INFO: MqttName thermostat
INFO: Debug 0
Client thermostat Connecting to Wi-Fi...Hilgenloh13
Locating devices...Found 3 devices.
Found device 0 with address: 3C1E0457CBD0 
Found device 1 with address: 3C610457DB22 
Found device 2 with address: 3C13E381F66D 
 swap devices ....
1 <-> 2swapped
0 <-> 1swapped
3C13E381F66D 
3C1E0457CBD0 
3C610457DB22 
....
```