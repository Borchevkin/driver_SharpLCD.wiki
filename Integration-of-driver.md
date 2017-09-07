Driver includes:

* ***sharpLCD.c***

* ***sharpLCD.h***

* ***font.h***

## 1. Physical connection

Connect BoosterPack with microcontroller using next pins:

* ***SPI SIMO***

* ***SPI CLK***

* ***SPI CS***

* ***LCD Enable***

## 2. Implementation of function for driver

For the driver it is necessary to implement a number of functions for its operation with the following signatures (function names can be changed):

* `void (*Write)(uint8_t * pData, uint16_t len)` - 

* `void (*SetCS)(void)` - 

* `void (*ClearCS)(void)` -

* `void (*SetDISP)(void)` -

* `void (*ClearDISP)(void)` -

* `void (*SetLSBFirst)(void)` -

* `void (*SetMSBFirst)(void)` -

* `void (*DelayMs)(uint32_t delayMs)` -

## 3. Initialization of driver

