The firmware code has been written in hierarchical order.

At the very bottom lies the WS2812 driver code, largely based on [cpldcpu light_ws2812 library](https://github.com/cpldcpu/light_ws2812), which exposes a set of functions to transmit data to WS2812 strips. These functions are highly time sensitive and tampering with their code can easily break them.

On top of the WS2812 driver code lies the strip hardware abstraction layer, which offers a variety of data structures, such as RGB structs, pixel buffers etc. as well as functions, such as setting the entire strip to a single color, code for animations, etc. to easily take control of the LED strip. The hardware abstraction layer is also responsible for wiring, scaling to the strip size and cross compatibility with other strip types (currently only with WS2812 strips and non-addressable strips).

The highest layer is the configuration layer, which allows for the customization of the controller firmware with very little effort using a configuration header. This high degree of flexibility in customization is also established trough the patch bank, consisting of up to 10 patch slots (0 - 9) which each can be assigned to a patch macro or even custom code.

Hardware input and patch switching is handled in the main file.

- [ws2812.*](WS2812-Drivers-Reference) - WS2812 driver code
- [time.*](Timing-Functions-Reference) - AVR timing functions
- [strip.*](Strip-HAL-Reference) - RGB strip hardware abstraction
- [config.h](Config-Reference) - Firmware configuration file
- [patch_macros.h](Patches-Overview) - Patch macros



