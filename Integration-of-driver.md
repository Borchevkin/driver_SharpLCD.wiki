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

* `void SHARPLCD_Write(uint8_t * pData, uint16_t len)` - 

* `void SHARPLCD_SetCS(void)` - 

* `void SHARPLCD_ClearCS(void)` -

* `void SHARPLCD_SetDISP(void)` -

* `void SHARPLCD_ClearDISP(void)` -

* `void SHARPLCD_SetLSBFirst(void)` -

* `void SHARPLCD_SetMSBFirst(void)` -

* `void DelayMs(uint32_t delayMs)` -

## 3. Initialization of driver

