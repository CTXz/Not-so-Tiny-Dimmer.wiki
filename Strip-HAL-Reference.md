The strip HAL, defined in `src/strip.h` and `src/strip.c`, exposes a set of data structures and functions to easily control the RGB strip. It is also responsible for wiring and cross compatibility with other strip types (currently only with WS2812 strips and non-addressable strips). The strip HAL makes up the biggest part of the firmware code.

- [Typedefs](#typedefs)
- [Structs](#structs)
  - [`substrp`](#substrp)
  - [`substrpbuf`](#substrpbuf)
  - [`pxl`](#pxl)
  - [`pxbuf`](#pxbuf)
- [Functions](#functions)


## Typedefs

|Typedef Name|Type|Description|
|------------|----|-----------|
|`RGB_t`|`uint8 [3]`|A three byte array to hold RGB values|
|`RGB_ptr_t`|`uint8_t *`|Pointer to a RGB array/object|
|`RGBbuf`|`RGB_t *`|A dynamic RGB object buffer|


## Structs

### `substrp`

Members:

|Type|Name|Description|
|----|----|-----------|
|`uint16_t`|length|Length of the substrip|
|`RGB_t`|rgb|RGB value of the substrip|

Description:

The sub strip data structure is used to split addressable RGB strips into multiple sub strips. Every sub strip has a length (number of pixels to reserve) and RGB value assigned to it. To apply sub strips, a [sub strip buffer](#substrpbuf) must be used, which can then be applied across the RGB strip using [`strip_apply_substrpbuf(substrpbuf strp)`](#stripapplysubstrpbufsubstrpbuf-strp).

### `substrpbuf`

Members:

|Type|Name|Description|
|----|----|-----------|
|`uint16_t`|n_substrps|Number of sub strips|
|`substrp *`|substrps|Pointer to a array of sub strip|

Description:

A buffer of [sub strips](#substrp). To apply a sub strip buffer across the RGB strip, use [`strip_apply_substrpbuf(substrpbuf strp)`](#stripapplysubstrpbufsubstrpbuf-strp). Sub strips are applied in order.

### `pxl`

Members:

|Type|Name|Description|
|----|----|-----------|
|`uint16_t`|pos|Position of the pixel|
|`RGB_t`|rgb|RGB value of the pixel|

Description:

Pixel objects can be used to address individual pixels on addressable RGB strips. To apply pixel objects, a [pixel buffer](#pxbuf) must be used, which can then be applied across the RGB strip using [`strip_apply_pxbuf(pxbuf *buf)`](#stripapplypxbufpxbuf-buf).

### `pxbuf`

Members:

|Type|Name|Description|
|----|----|-----------|
|`uint16_t`|size|Size of the pixel buffer|
|`pxl *`|buf|Pointer to a *sorted* dynamic array of pixels|

*Do not attempt to set pixel buffers manually, use the helper functions instead!*

Description:

Certain effects may only require access to individual pixels. Depending on the strip size, allocating an RGB buffer with the size of the LED strip may be a very memory expensive operation, especially when there is only 512 Bytes of memory available. At the expense of run time and with the assistance of helper functions, pixel buffers allow one to address pixels individually while only allocating as many pixel objects as necessary. Due to the way the WS2812 strips work, these pixel objects must be stored in correct order (by position).

To initialize a pixel buffer and add or remove pixels without needing to care about their order, the following helper functions have been provided:

- [`pxbuf_init(pxbuf *buf)`](#pxbufinitpxbuf-buf)
- [`pxbuf_insert(pxbuf *buf, uint16_t pos, RGB_t rgb)`](#pxbufinsertpxbuf-buf-uint16t-pos-rgbt-rgb)
- [`pxbuf_remove(pxbuf *buf, uint16_t index)`](#pxbufremovepxbuf-buf-uint16t-index)
- [`pxbuf_remove_at(pxbuf *buf, uint16_t pos)`](#pxbufremoveatpxbuf-buf-uint16t-pos)

To print a pixel buffer across the RGB strip, use [`strip_apply_pxbuf(pxbuf *buf)`](#stripapplypxbufpxbuf-buf).

## Functions

TODO