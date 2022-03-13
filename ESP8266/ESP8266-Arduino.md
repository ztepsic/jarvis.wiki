Libraries used:
* [Adafruit DHT sensor library](https://github.com/adafruit/DHT-sensor-library) (v1.4.1)
* [ArduinoJson - An elegant and efficient JSON library for embedded systems.](https://github.com/bblanchon/ArduinoJson) (6.17.2)
* [SSD1306 oled driver library for 'monochrome' 128x64 and 128x32 OLEDs!](https://github.com/adafruit/Adafruit_SSD1306) (2.4.3)
* [TickerScheduler - Simple scheduler for ESP8266 Arduino based on Ticker](https://github.com/Toshik/TickerScheduler)

---

## Links
### General
* [NodeMCU Devkit](https://github.com/nodemcu/nodemcu-devkit)
* [NodeMCU firmware](https://github.com/nodemcu/nodemcu-firmware) - lua based interactive firmware for mcu like esp8266
* [NodeMCU documentation](http://nodemcu.readthedocs.io/en/master/)
* [Comparison of ESP8266 NodeMCU development boards](http://frightanic.com/iot/comparison-of-esp8266-nodemcu-development-boards/)

### Libraries
* [Adafruit DHT sensor library](https://github.com/adafruit/DHT-sensor-library/) - Arduino library for DHT11DHT22, etc Temp & Humidity Sensors
* [ESP8266 core for Arduino](https://github.com/esp8266/Arduino)

### Tutorials
* [Programming ESP8266 ESP-12E NodeMCU Using Arduino IDE - a Tutorial](http://www.instructables.com/id/Programming-ESP8266-ESP-12E-NodeMCU-Using-Arduino-/)
* [Complete Guide for DHT11/DHT22 Humidity and Temperature Sensor With Arduino](http://randomnerdtutorials.com/complete-guide-for-dht11dht22-humidity-and-temperature-sensor-with-arduino/)
* [ESP8266 Temperature / Humidity Webserver](https://learn.adafruit.com/esp8266-temperature-slash-humidity-webserver/)
* [Using NodeMCU Lua](https://learn.adafruit.com/adafruit-huzzah-esp8266-breakout/using-nodemcu-lua)
* [NodeMVCU ESP8266 Detailed Review](https://www.make-it.ca/nodemcu-arduino/nodemcu-details-specifications/)

---

## ESP8266 ESP-12E NodeMCU (4MBytes flash version)

| | Amica NodeMCU | LoLin NodeMCU  |
| ---: |:---:| :---:|
| Microcontroller | ESP-8266 32-bit | ESP-8266 32-bit |
| NodeMCU Model	| **Amica** | **LoLin** |
| NodeMCU Size | **49mm x 26mm** | **58mm x 32mm** |
| Pin Spacing | **0.9" (22.86mm)** | **1.1" (27.94mm)** |
| Clock Speed | 80 MHz | 80 MHz |
| USB to Serial	| **CP2102** | **CH340G** |
| USB Connector	| Micro USB | Micro USB |
| Operating Voltage	| 3.3V | 3.3V |
| Input Voltage	| 4.5V-10V | 4.5V-10V |
| Flash Memory/SRAM	| 4 MB / 64 KB | 4 MB / 64 KB |
| Digital I/O Pins | 11 | 11 |
| Analog In Pins | 1 | 1 |
| ADC Range	| 0-3.3V | 0-3.3V |
| UART/SPI/I2C | 1 / 1 / 1 | 1 / 1 / 1 |
| WiFi Built-In	| 802.11 b/g/n | 802.11 b/g/n |
| Temperature Range	| -40C - 125C | -40C - 125C |

---
### ESP-12E (Amica) - 2nd generation / v1.0 / V2 
* Install CP2102 (CP210x) driver
    * [CP210x drivers - Silicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
* Info
    * [NodeMCU Amica V2](https://www.hackster.io/javagoza/nodemcu-amica-v2-road-test-2e8bff)

![ESP8266 ESP-12E NodeMCU - Amica - Physical pins](./img/nodemcu_esp8266_amica.jpg)
[[img/nodemcu_esp8266_amica.jpg]]

![ESP8266 ESP-12E NodeMCU - Amica - Front](./img/nodemcu_esp8266_amica_front.jpg)
[[img/nodemcu_esp8266_amica_front.jpg]]

![ESP8266 ESP-12E NodeMCU - Amica - Back](./img/nodemcu_esp8266_amica_back.jpg)
[[img/nodemcu_esp8266_amica_back.jpg]]

![ESP8266 ESP-12E NodeMCU - Amica - Pin mapping](./img/nodemcu_esp8266_amica_pins.jpg)
[[img/nodemcu_esp8266_amica_pins.jpg]]

### ESP-12E (LoLin) - V3
* Install CH340G driver
    * [CH340-Drivers](https://github.com/HobbyComponents/CH340-Drivers)
    * [CH340 drivers Sparkfun](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all)
* Info
    * [Getting Started With ESP8266(LiLon NodeMCU V3) Complete Guide for IoT Startup With Example(as Server)](https://www.instructables.com/Getting-Started-With-ESP8266LiLon-NodeMCU-V3Flashi/)

![ESP8266 ESP-12E NodeMCU - LoLin - Physical pins](./img/nodemcu_esp8266_lolin.jpg)
[[img/nodemcu_esp8266_lolin.jpg]]

![ESP8266 ESP-12E NodeMCU - LoLin - Pin mapping](./img/nodemcu_esp8266_lolin_pins.jpg)
[[img/nodemcu_esp8266_lolin_pins.jpg]]

---

## Sensors
### DHT22/AM2302 Digital temperature and humidity sensor module

| DHT Pin | Connect to  |
| :---: |:---:|
| 1 | 5V |
| 2	| Any digital GPIO; also connect a 10k Ohm pull-up resistor |
| 3	| Dont' connect |
| 4| GNC |

* Info
    * [Complete Guide for DHT11/DHT22 Humidity and Temperature Sensor With Arduino](https://randomnerdtutorials.com/complete-guide-for-dht11dht22-humidity-and-temperature-sensor-with-arduino/)

### 0.96" I2C IIC SPI Serial 128X64 OLED LCD Display SSD1306 for 51 STM32 Arduino
* Info
    * [OLED I2c Display With Arduino](https://www.instructables.com/Monochrome-096-i2c-OLED-display-with-arduino-SSD13/)

![ESP8266 ESP-12E NodeMCU - LoLin - Pin mapping](./img/I2C_SPI_128X64_OLED_SSD1306.jpg)
[[img/I2C_SPI_128X64_OLED_SSD1306.jpg]]

