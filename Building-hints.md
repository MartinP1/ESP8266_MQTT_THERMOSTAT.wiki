= IDEs =

== Arduino ==

* built with IDE 2.x.y

=== Retrieve path for binary ===
Sample Output of build process

```
home/martin/.arduino15/packages/esp32/tools/esp-x32/2405/bin/xtensa-esp32-elf-size -A /home/martin/.cache/arduino/sketches/4E382C76DB4353F56EC37A4347C2B97E/MQTT_DS18B20.ino.elf
Sketch uses 953412 bytes (72%) of program storage space. Maximum is 1310720 bytes.
Global variables use 46652 bytes (14%) of dynamic memory, leaving 281028 bytes for local variables. Maximum is 327680 bytes.
```
Path is ```~/-cache/arduino/<some long UUID>```

Binary is preserved there...


