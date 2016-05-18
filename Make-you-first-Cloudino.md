You could use any ESP8266 module available as your Cloudino. 

![ESP8266](https://github.com/Cloudino/Cloudino-Doc/raw/master/esp.jpg)

After flashing the Cloudino firmware into a module, it becomes a **“Cloudino WiFi Cloud Connector”**. So you can start to configure you Cloudino with the Web Interface and connect you module to the Cloudino Server. Please following the instructions below to make you Cloudino step by step:

1. Download the Cloudino latest [firmware](http://cloudino.io/firmware/cloudino/esp-12/Cloudino.bin)
2. Connect the ESP8266 module with a USB-Serial(TTL) convertor. 
3. Boot the module into “Download mode” by powering on with GPIO2 pulled up to VCC while GPIO0 and GPIO15 pulled down to GND (1K ~ 10K ohm resistors are required, don’t connect the pins to VCC/GND directly!).
4. Write the Cloudino.bin into ESP8266 with [esptool.py](https://github.com/tommie/esptool) (a simple, platform independent, open source replacement for the offical XTCOM tool) ./esptool.py write_flash 0x00000 Cloudino.bin
5. Pull GPIO0 back to VCC, so the module will boot normally. 
6. [Configuring the WiFi Cloud Connector](https://github.com/Cloudino/Cloudino-Doc/wiki/Cloudino-WiFi-Connector-Configuration)

### Examples of connections:

![FTDI-ESP-01](https://github.com/Cloudino/Cloudino-Doc/raw/master/ESP-01_Connection_Diagram.PNG)
![FTDI-ESP-12](https://github.com/Cloudino/Cloudino-Doc/raw/master/scheme-full.jpg)