**Welcome to the ESP8266_countdown wiki!**

_The project goal is to display (countdown) when you need to leave home to catch specific lines of the Budapest public transportation._

**This project consists of:**
 - Web service to compute and share the time to leave home
 - ESP8266 Arduino to comunicate with the web server and output the coutdown
 - A display SSD1306 to show the countdown
 - Cables and Wi-Fi

**Web service:** tbd

**ESP8266 Arduino:** 
_Libraries to be used:_
 - WiFi - to get information about public transportation
 - Ticker - to count time
 - I2C - to communicate with the display
 

Refereces:
[Guide for I2C OLED Display with Arduino](https://randomnerdtutorials.com/guide-for-oled-display-with-arduino/)