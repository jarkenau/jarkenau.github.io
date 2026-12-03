---
title: Notes on debouncing buttons
---
A mechanical button does not switch cleanly. For a few milliseconds after a press, the contacts bounce and the input flips between high and low many times. Read naively, one press looks like several.

## Two common fixes

**In hardware**, an RC filter smooths the signal before it reaches the pin. **In software**, you only accept a new state once it has stayed stable for a few milliseconds:

```c
if (raw != last_raw) { last_change = now; last_raw = raw; }
if (now - last_change > 10 && raw != state) { state = raw; on_change(state); }
```

The software version costs nothing extra on the board, which is why I use it most of the time.
