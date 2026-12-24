# Digital_StopWatch


# Digital Stopwatch using 555 Timer and CD4033

A two-digit digital stopwatch (**00–99 seconds**) built without a microcontroller and simulated in **Proteus**.

## Main Concept
1. A **555 timer** in astable mode generates a clock of about **1 Hz**.
2. The first **CD4033** counts these pulses and drives the **units** display.
3. Its carry out (CO) clocks the second CD4033 once every 10 counts, which drives the **tens** display.
4. The CD4033 is a decade counter with a built-in 7-segment decoder, so no separate decoder IC is needed.

```
555 Timer (1 Hz) -> CD4033 (units) --carry--> CD4033 (tens)
                          |                        |
                    7-segment display        7-segment display
```

## Clock Frequency
With R4 = 33 kΩ, R1 = 56 kΩ and C1 = 10 µF:

**f = 1.44 / ((R4 + 2 × R1) × C1) ≈ 0.99 Hz**

Each count is therefore about one second.

## Components
| Component | Quantity |
|---|---|
| NE555 timer | 1 |
| CD4033 counter/decoder | 2 |
| 7-segment display (common cathode) | 2 |
| Resistors: 33 kΩ, 56 kΩ, 100 kΩ | 1 each |
| Capacitor: 10 µF | 1 |
| Push button / switch | 2 |

## Controls
| Control | Function |
|---|---|
| Start/Stop | Connects the 555 timing network to the supply. Open it to pause the count. |
| Reset | Sets both counters to 00. |

## How to Run
1. Open the project file in Proteus.
2. Start the simulation.
3. Close the Start/Stop switch to begin counting.
4. Open it to pause.
5. Press Reset to return to 00.

## Hardware Notes
- Connect the LT pin (pin 14) of both CD4033 ICs to ground.
- Add a current-limiting resistor (about 330 Ω) to each display segment.
- Add a 10 nF capacitor from 555 pin 5 to ground for a stable clock.
- Timing accuracy depends on resistor and capacitor tolerance.
