---
title: Solar weather station
summary: A rooftop station that logs temperature, humidity and wind, running for months on a small solar panel.
year: 2026
order: 1
thumbnail: /assets/img/projects/weather.svg
---
A weather station built from off-the-shelf sensors, a microcontroller and a palm-sized solar panel. It wakes every five minutes, takes a reading, sends it over the radio and goes back to sleep.

## Hardware

- Microcontroller with a deep-sleep mode in the microamp range
- Temperature and humidity sensor on I²C
- Cup anemometer read with a hardware counter, so the CPU can stay asleep
- 1 W solar panel charging a single Li-ion cell

## What I learned

Most of the energy budget went into the radio, not the sensors. Sending fewer, larger packets did more for battery life than any other change.
