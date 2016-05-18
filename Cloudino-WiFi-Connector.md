The WiFi Cloud Connector is based on the ESP8266 module and is one of the main component of the Cloudino Platform which allows you to connect any Arduino or Microcontroller to the Internet in simple way.

The WiFi Cloud Connector is not like an Arduino shield, is an other processor working in parallel dedicated only to the network layer including the IoT protocols, leaving the Arduino dedicated to the connectivity with the sensors and actuators, while allowing reprogramming Arduino via WiFi or Cloud.

## Cloudino Connector 

![Cloudino CC](https://github.com/Cloudino/Cloudino-Doc/raw/master/Cloudino.png)

If you want to make your own Cloudino Module you can start with:
* [Cloudino Connector Squema](https://github.com/Cloudino/Cloudino-Doc/wiki/Cloudino-WiFi-Connector-Schema)
* [Make your first Cloudino](https://github.com/Cloudino/Cloudino-Doc/wiki/Make-your-first-Cloudino)

## Features (Cloudino Cloud Connector)
* Simple Wifi Web Configuration (Access Point)
* Captive Portal
* Based on low cost ESP8266
* Arduino IDE Integration
* Wifi and Cloud Arduino Programming
* Built in IoT Protocols
  * Cloudino Protocol
  * Orion Context Broker (FIWARE)
  * MQTT
  * COAP
* mDNS Support
* JavaScript Interpreter
* Basic Authentication
* OTA Updates

## Features (ESP Module)

* 32-bit RISC CPU: Tensilica Xtensa LX106 running at 80 MHz
* 64 KiB of instruction RAM, 96 KiB of data RAM
* External QSPI flash - 512 KiB to 4 MiB (up to 16MiB is supported)
* IEEE 802.11 b/g/n Wi-Fi
  * Integrated TR switch, balun, LNA, power amplifier and matching network
  * WEP or WPA/WPA2 authentication, or open networks
* +19.5dBm output power in 802.11b mode
* Power down leakage current of <10uA
* 4MB Flash Memory
* 16 GPIO pins
* SPI, I²C,
* I²S interfaces with DMA (sharing pins with GPIO)
* UART on dedicated pins, plus a transmit-only UART can be enabled on GPIO2
* 1 10-bit ADC