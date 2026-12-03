---
title: Making a sensor last a year on a coin cell
---
A coin cell holds very little energy, so a sensor that should run for a year has to spend almost all of its life asleep. The work is mostly about finding where the current goes.

## Measure first

Before changing any code, measure the sleep current. A single pull-up resistor or an LED left on can draw more than the microcontroller itself.

## Sleep as deeply as you can

Turn off every peripheral you are not using, and wake on a timer or an interrupt instead of polling.

## Batch the radio

Sending one packet costs far more than taking one reading. Collect several readings and send them together.

```c
for (;;) {
    read_sensor(&buf[n++]);
    if (n == BATCH) { radio_send(buf, n); n = 0; }
    deep_sleep(MINUTES(5));
}
```
