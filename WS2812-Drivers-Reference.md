<!-- omit in toc -->
# WS2812 driver code

The core WS2812 driver code is defined in [`src/ws2812.c`]() and exposes a set of core functions to drive the WS2812 strip. The code is largely based on [cpldcpu light_ws2812 library](https://github.com/cpldcpu/light_ws2812).

- [`ws2812_prep_tx()`](#ws2812preptx)
- [`ws2812_tx_byte(uint8_t byte)`](#ws2812txbyteuint8t-byte)
- [`ws2812_wait_rst()`](#ws2812waitrst)
- [`ws2812_end_tx()`](#ws2812endtx)

## `ws2812_prep_tx()`

Description:

Prepares for a data transmission to the WS2812 strip. Always call this function before calling ws2812_tx_byte()!

## `ws2812_tx_byte(uint8_t byte)`

Parameters:

|Type|Name|Description|
|----|----|-----------|
|`uint8_t`|byte|Byte to be transmitted|

Description:

Transmits a byte of data to the WS2812. Toggling this function three times consecutively sets a pixel. After every third consecutive transmission, the next pixel is written to. **Transmissions must take place consecutively**, or else there's a risk that the timing fails and the strip will either be written to incorrectly, or not be written to at all.

## `ws2812_wait_rst()`

Description:

Waits for the WS2812 to reset.

## `ws2812_end_tx()`

Description:

Ends data transmission with the WS2812 by restoring the status register to its previous state and re-enabling interrupts. Always call this function after data transmission is complete!