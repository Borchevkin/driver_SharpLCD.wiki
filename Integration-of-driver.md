Driver includes 3 files:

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

* `void SHARPLCD_SetVCOM(void)` - Set Vcom pin

* `void SHARPLCD_ClearVCOM(void)` - Clear Vcom pin

* `_Bool SHARPLCD_GetVCOM(void)` - Get Vcom value

* `void SHARPLCD_SetDISP(void)` - Set display ON

* `void SHARPLCD_ClearDISP(void)` - Turn off display

* `void SHARPLCD_SetLSBFirst(void)` -  Set LSB (Least significant byte) order for command

* `void SHARPLCD_SetMSBFirst(void)` - Set MSB (Most significant byte) order for command

* `void DelayMs(uint32_t delayMs)` - Delay in milliseconds

## 3. Initialization of driver

Before you start using the driver, you need to initialize it with the structure `sharplcd_t`

```C
/* Create sctructure var for Sharp LCD */

sharplcd_t sharplcd;

...

/* Assign functions */
sharplcd.Write = SHARPLCD_Write;
sharplcd.SetCS = SHARPLCD_SetCS;
sharplcd.ClearCS = SHARPLCD_ClearCS;
sharplcd.SetVCOM = SHARPLCD_SetVCOM;
sharplcd.ClearVCOM = SHARPLCD_ClearVCOM;
sharplcd.GetVCOM = SHARPLCD_GetVCOM;
sharplcd.SetDISP = SHARPLCD_SetDISP;
sharplcd.ClearDISP = SHARPLCD_ClearDISP;
sharplcd.SetLSBFirst = SHARPLCD_SetLSBFirst;
sharplcd.SetMSBFirst = SHARPLCD_SetMSBFirst;
sharplcd.DelayMs = DelayMs;

SHARPLCD_Init(&sharplcd);
```

Typically, the `sharplcd` variable must be in the global scope for convenience with the driver.

## 4. Sharp LCD - implementation of frame cleaning

Before you make changes to a frame and display it, you need to clear it using the function `SHARPLCD_ClearFrameBuffer(&sharplcd);`, where:

* `&sharplcd` - address of an initialized variable of type `sharplcd_t`.

## 5. Sharp LCD - implementation of the output of the frame on the display

To display a frame, use the function `SHARPLCD_ShowFrame(&sharplcd);`, where:

* `&sharplcd` - address of an initialized variable of type `sharplcd_t`.

## 6. Sharp LCD - implementation of adding a line to the frame

To add a line to the frame, use the function `SHARPLCD_AddLineToBuffer(&sharplcd, x1, x2, y);`, where:

* `&sharplcd` - address of an initialized variable of type `sharplcd_t`.

* `x1` - coordinate of the first point on the horizontal plane.

* `x2` - coordinate of the second point on the horizontal plane.

* `y` - line number on vertical plane.

## 7. Sharp LCD - implementation of adding a rectangle to the frame

To add a rectangle to the frame, use the function `SHARPLCD_AddRectToBuffer(&sharplcd, x1, x2, y1, y2);`, where:

* `&sharplcd` - address of an initialized variable of type `sharplcd_t`.

* `x1` - coordinate of the first point on the horizontal plane.

* `x2` - coordinate of the second point on the horizontal plane.

* `y1` - coordinate of the first point on the vertical plane.

* `y2` - coordinate of the second point on the vertical plane.

## 8. Sharp LCD - implementation of adding text to the frame

To add text to a frame, use the function `SHARPLCD_AddTextToBuffer(&sharplcd, text, lineNo, options);`, where:

* `&sharplcd` - address of an initialized variable of type `sharplcd_t`.

* `text` - the text to be processed and entered into the frame.

* `lineNo` - line number on vertical plane.

* `options` - select normal(0), inverted(1) or rewritable(5) text.

## 9. Sharp LCD - implementation of adding an array to the frame

To add an array to a frame, use the function `SHARPLCD_AddArrayToBuffer(&sharplcd, bitmap, width, height, lineNo, options);`, where:

* `&sharplcd` - address of an initialized variable of type `sharplcd_t`.

* `bitmap` - The name of the array to be included in the frame.

* `width` - Column value in two-dimensional array.

* `height` - Row value in two-dimensional array.

* `lineNo` - line number on vertical plane.

* `options` - select normal(0) or inverted(1) implementation.