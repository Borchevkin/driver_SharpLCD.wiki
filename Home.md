# driver_SharpLCD wiki


This wiki is dedicated to a project ***driver_SharpLCD*** - implementation of driver Sharp LCD BoosterPack.

## Modules which were used in test project:

1. Sharp LCD BoosterPack (430BOOST-SHARP96)
2. EFM32 Giant Gecko Starter Kit

## Links to a software:
1. [Simplicity Studio](https://www.silabs.com/products/development-tools/software/simplicity-studio)

## Documentation for Sharp LCD BoosterPack and LS013B4DN04 display particulary

* [Sharp LCD BoosterPack User Guide](http://www.ti.com/lit/pdf/slau553)

* [Sharp LCD BoosterPack Hardware Files](http://www.ti.com/lit/zip/slac643)

* [LS013B4DN04 Datasheet](http://www.mouser.com/ds/2/365/LS013B4DN04(3V_FPC)-204284.pdf)

* [Sharp Memory LCD Programming](http://embeddedartists.com/sites/default/files/support/datasheet/Memory_LCD_Programming.pdf)

## EFM32 Happy Gecko Starter Kit - STK3400 Documentation

* [STK3400 User Guide](https://www.silabs.com/documents/public/user-guides/ug255-stk3400-user-guide.pdf)

* [EFM32HG322 Datasheet](https://www.silabs.com/documents/public/data-sheets/EFM32HG322.pdf)

* [EFM32 Happy Gecko Reference Manual](https://www.silabs.com/documents/public/reference-manuals/EFM32HG-RM.pdf)

* [Happy Gecko SDK](https://siliconlabs.github.io/Gecko_SDK_Doc/efm32hg/html/index.html)

## EFM32 Giant Gecko Starter Kit - STK3700 Documentation

* [STK3700 User Guide](https://www.silabs.com/documents/public/user-guides/efm32gg-stk3700-ug.pdf)

* [EFM32GG990 Datasheet](https://www.silabs.com/documents/public/data-sheets/EFM32GG990.pdf)

* [EFM32 Giant Gecko Reference Manual](https://www.silabs.com/documents/public/reference-manuals/EFM32GG-RM.pdf)

* [Giant Gecko SDK](https://siliconlabs.github.io/Gecko_SDK_Doc/efm32gg/html/index.html)

## Links to other sources and libraries

* [Sharp Memory LCD for Mbed Library](https://developer.mbed.org/components/13-SHARP-Memory-LCD/)

* [Sharp Memory LCD Programming Examples for MSP430G2](http://www.ti.com/lit/zip/slac435)

* [Emedded Artists Sharp Memory Display - Datasheet, Sample Code and more](http://embeddedartists.com/products/displays/lcd_135_memory.php)

* [Basic Library For Sharp Memory Display](https://github.com/astuder/MSP430-sharp-LS013B4DN02-memory-display/tree/master/energia)

* [Example for Sharp Memory Display](https://github.com/astuder/MSP430-sharp-LS013B4DN02-memory-display)

## Connecting to the Sharp Memory LCD BoosterPack

Format: [BoosterPack Pinout] <-> [Pin EFM32]

* SPI SIMO <-> PD0
* SPI CLK <-> PD2
* SPI CS <-> PD3
* External COM Inversion <-> PD5
* LCD Enable <-> PD6
* +3.3V <-> 3V3
* GND <-> GND

## Information about VCOM

First please read:

* [Control LCD Displays (on Russian)](http://www.mirpu.ru/lcd/36-lcdmatrix/212-polaritylcd.html)

* [LCD screens don't flicker - or do they?](http://www.intersil.com/content/dam/Intersil/documents/an12/an1208.pdf)
