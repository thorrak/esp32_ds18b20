# esp_ds18b20

This is an amalgam of the two esp-idf component libraries published by Espressif to handle communication with OneWire-based DS18b20 temperature sensors:

- https://components.espressif.com/components/espressif/ds18b20/versions/0.2.0/readme
- https://components.espressif.com/components/espressif/onewire_bus/versions/1.0.4/readme

This exists purely to make it easier to conditionally include it for builds targeting ESP32-based devices in projects that also target the ESP8266 (on which these libraries will not work)

This is licensed by Espressif under Apache 2.0
