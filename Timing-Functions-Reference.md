To keep track of time, an abstract millisecond ticking timer has been implemented. To use the timer, the `reset_timer()` and `ms_passed()` functions have been defined in `src/timer.c`, which allow one to reset the timer to zero, and read how many milliseconds have passed since the last timer reset. Both functions rely on a global timer counter which increases with every timer0 overflow interrupt.

The implementation of such a primitive abstract timer has its advantages as well disadvantages. Its strength lies in its simplicity in use. The large disadvantage is that only one function may use the timer at any time, or else there is a risk of running into a hazard. Since the Tiny dimmer must only display one patch at a time, such hazards should not occur.


- [`ISR(TIMER0_OVF_vect)`](#isrtimer0ovfvect)
- [`reset_timer()`](#resettimer)
- [`ms_passed()`](#mspassed)

## `ISR(TIMER0_OVF_vect)`

Description:

Increases the timer counter every time timer0 overflow interrupt is triggered.

## `reset_timer()`

Description:

Resets the the timer.

## `ms_passed()`

Returns:

|Type|Description|
|----|-----------|
`unsigned long`|Time in ms, that has passed since the last reset.|

Description:

Returns the Time in ms, that has passed since the last reset.

