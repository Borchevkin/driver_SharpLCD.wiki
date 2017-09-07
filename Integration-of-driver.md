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

* `void SHARPLCD_Write(uint8_t * pData, uint16_t len)` - function for transfer data.

* `void SHARPLCD_SetCS(void)` - Pullup CS line for select display

* `void SHARPLCD_ClearCS(void)` - Clear CS

* `void SHARPLCD_SetDISP(void)` - Set display ON

* `void SHARPLCD_ClearDISP(void)` - Turn off display

* `void SHARPLCD_SetLSBFirst(void)` -  Set LSB (Least significant byte) order for command

* `void SHARPLCD_SetMSBFirst(void)` - Set MSB (Most significant byte) order for command

* `void DelayMs(uint32_t delayMs)` - Delay in milliseconds

## 3. Initialization of driver

