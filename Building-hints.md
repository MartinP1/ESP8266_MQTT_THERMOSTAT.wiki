# IDEs

## Arduino

* built with IDE 2.x.y
* Local project path is "/home/martin/github/ESP8266_MQTT_THERMOSTAT"
### Build Target

* Tests with WEMOS D1 MINI ESP32
* Productive with LOLIN S2 mini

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

### Find device 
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
....
```

### Push binaries to SMB-Share and programm ESP on different system

```
artin@DebianTest:~$ pipx install esptool
⣻ upgrading shared libraries
```
## Regressions, related Bugs

### 09-MAR-2025 Boot Loop in 3.1.0 version of ESP32

See https://github.com/me-no-dev/ESPAsyncWebServer/issues/1455

Downgraded to 3.0.7 - fixed problems with 3.1.0 and 3.1.1 (No newer Versions available)

```
11:19:07.396 -> *** SETUP ***
11:19:07.428 -> INFO: MqttName TestThern
11:19:07.428 -> WARN: No Debug setting found in preferences
11:19:07.428 -> Client TestThern Connecting to Wi-Fi...Hilgenloh13
11:19:07.524 -> Locating devices...Found 0 devices.
11:19:07.524 ->  swap devices ....
11:19:13.781 -> Connected to Wi-Fi -  Signal strength:-71
11:19:13.781 -> Connecting to MQTT...
11:19:13.781 -> 
11:19:13.781 -> assert failed: tcp_alloc /IDF/components/lwip/lwip/src/core/tcp.c:1851 (Required to lock TCPIP core functionality!)
11:19:13.781 -> 
11:19:13.781 -> 
11:19:13.781 -> Backtrace: 0x40082881:0x3ffb5260 0x4008c689:0x3ffb5280 0x40092ada:0x3ffb52a0 0x400f3313:0x3ffb53d0 0x400f3489:0x3ffb53f0 0x400dad5b:0x3ffb5410 0x400d2fac:0x3ffb5460 0x400d3247:0x3ffb54a0 0x400d3273:0x3ffb54c0 0x400d29b5:0x3ffb54e0 0x400d8099:0x3ffb55c0 0x400d80b5:0x3ffb56a0 0x4008d3d2:0x3ffb56c0
```
![grafik](https://github.com/user-attachments/assets/f28d9edc-30c7-4c93-acff-28c2ae9d79ff)


