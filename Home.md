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
## touch and Arduino nano or mega
T_IRQ n.c.
T_DO  Data out (miso) 12
T_DIN Data in  (miso) 11)
T_CS  clock select    ? 
T_CLK clock           13
## with esp32
T_DO  Data out (miso) 19 or 12 (esp32)
T_DIN Data in  (miso) 23 or 13 (esp32)
T_CS  clock select    15 or 21 (esp32)
T_CLK clock           18 or 14 (esp32)

# Display
## Arduino nano or mega
SDO (miso) optional   12
LED 3 Volt
SCK CLK               13
SDI (mosi)            11
DC / RS               D9
Reset                 D8
CS                    10
## Display and esp32
SDO (miso) optional   19 or 12 (esp32)
LED 3 Volt
SCK CLK               18 or 14 (esp32)
SDI (mosi)            23 or 13 (esp32) 
DC / RS               25 or 2  (esp32)
Reset                 14 or 4  (esp32)
CS                    5  or 15 (esp32)

# SD-Card
SD_SCK CLK            13 (nano) - 18 or 14 (esp32)
SD_Miso               12 (nano) - 19 or 12 (esp32)
SD_Mosi               11 (nano) - 23 or 13 (esp32)
SD_CS                 d4 (nano) - D4 or D5 (esp32)

ILI9341 Standard SPI VSPI TFT_eSPI von Bodmer on esp32 
miso 19
mosi 23
CLK  18
