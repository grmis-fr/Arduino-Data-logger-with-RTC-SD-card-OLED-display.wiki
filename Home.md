Welcome to the Arduino-Data-logger-with-RTC-SD-card-OLED-display wiki!

![](https://github.com/grmis-fr/Arduino-Data-logger-with-RTC-SD-card-OLED-display/blob/master/20180928_085950.jpg)

# Arduino-Data-logger-with-RTC-SD-card-OLED-display

This code is for an Arduino UNO (or equivalent) connected to:
  - A real time clock DS3231 (RTC) module (I2C interface).
  - A SD card reader (with SPI interface).
  - an SSD1306 OLED display (I2C interface)


The systems monitors the changes of state of an digital pin (#2) of the Arduino, and writes time and date of each change to the SD card (file "data.txt"). As a bonus, the temperature (from the internal RTC temperature sensor) is also written to the file. When booting, if the file "data.txt" does not exist, it is created. Othewise the data are appended to it.

It is also possible to set the time and date of the RTC using a special file on the SD card ("setdate.txt"). Finally, the OLED display shows the time of each change of the input pin.