Welcome to the barograph_esp32_bme280_TFT_eSPI wiki!

Hardware needed:
BME280 Sensor module
ESP32 microcontroller
TFT Display with 2.2" or 2.4" or 2.8", driver depending on display type.
Here I used the TFT driver ILI9341 for 2.2" TFT display 320x240.

Software
libraries installed with arduino software



pages with infomation: 
https://www.arbutus.ecogium.fr/fr/the-boat/electronic-equipment/barograph-arbutus/
http://www.antarctic-adventures.de/projects.html#Barograph
https://github.com/PauloDevelo/Barograph
https://www.elektormagazine.de/labs/barograph-with-arduino-and-22-tft-screen


TJCTM24024 2.4“ TFT SPI 320 x 240 Display, touch, SD Card reader
Driver Library TFT_eSPI from Bodmer

# Touch
## Touch - Arduino nano or mega
1. T_IRQ - n.c.
1. T_DO  Data out (miso) - 12
1. T_DIN Data in  (miso) - 11
1. T_CS  clock select    - ? 
1. T_CLK clock           - 13
## Touch - esp32
1. T_DO  Data out (miso) - 19 or 12 (esp32)
1. T_DIN Data in  (miso) - 23 or 13 (esp32)
1. T_CS  clock select    - 15 or 21 (esp32)
1. T_CLK clock           - 18 or 14 (esp32)

# Display
## Display - Arduino nano or mega
1. SDO (miso) optional   - 12
1. LED 3 Volt
1. SCK CLK               - 13
1. SDI (mosi)            - 11
1. DC / RS               - D9
1. Reset                 - D8
1. CS                    - 10
## Display - esp32
1. SDO (miso) optional   - 19 or 12 (esp32)
1. LED 3 Volt
1. SCK CLK               - 18 or 14 (esp32)
1. SDI (mosi)            - 23 or 13 (esp32) 
1. DC / RS               - 25 or 2  (esp32)
1. Reset                 - 14 or 4  (esp32)
1. CS                    - 5  or 15 (esp32)

# SD-Card
## SD Card - Arduino nano or mega
1. SD_SCK CLK            - 13
1. SD_Miso               - 12
1. SD_Mosi               - 11
1. SD_CS                 - d4
## SD Card - esp32
1. SD_SCK CLK            - 18 or 14 (esp32)
1. SD_Miso               - 19 or 12 (esp32)
1. SD_Mosi               - 23 or 13 (esp32)
1. SD_CS                 - D4 or D5 (esp32)

# ****ILI9341 Standard SPI VSPI TFT_eSPI von Bodmer on esp32 
1. miso 19
1. mosi 23
1. CLK  18
