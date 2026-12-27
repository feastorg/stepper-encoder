---
title: "Testing"
description: "First power-up and results."
---

# Testing

The board is not built, so nothing has been measured. If a step fails, switch off, do what it says, and
repeat it before you go on.

- **You need** a bench supply with a current limit and an output switch; a meter; a short Cat5e cable cut
  in half, the **pigtail**; a straight shielded Cat5e cable of 1 m or less; the magnet of the
  [README](../README.md#magnet-and-mounting); a compass or a second magnet; thin wire and two jumper
  wires with pins; and for steps 4 to 8 a
  [Slice_STPC](https://github.com/feastorg/Slice_STPC/blob/main/docs/testing.md) that has passed steps 1
  to 7 of its page. The angle cannot be read without it.
- **What can hurt:** nothing here can hurt you, but a wrong plug destroys the board. J1 is no network
  port. A PoE or CAN fieldbus cable puts up to 48 V on it. Keep the magnet away from cards and
  pacemakers.
- **"Switch off"** means: the supply's output off, or on Slice_STPC USB out, then its 12 V off. Plug and
  unplug J1 only then.

## Before power

1. **Look.** Lay the board on something that does not conduct. J1's pins 9 to 12, the LEDs', are close to
   D1: no solder bridge there. No bridge between J1's eight signal pins.
2. **Measure,** meter on ohms, J1 empty. The pins' names are on the outer side.

   | Between | Good | If not |
   | --- | --- | --- |
   | +5 V (D1's banded end) and GND (its other end), red on the band | climbs above 1 kΩ | near 0: a short, or a bridge from J1 to D1 |
   | TP1 (3V3) and TP2 (GND), red on TP1 | climbs above 1 kΩ | near 0: a short near U1 to U4 |
   | J1 pins 1 and 2 (SCK), then 7 and 8 (CS) | 115 to 125 Ω | open: R1 or R2, or a joint at J1. Near 0: a bridge |
   | J1 pins 3 and 6 (MISO) | above 1 kΩ | near 0: a bridge at J1 |
   | J1 pins 1, 3, 6 and 8, each to +5 V and to GND | above 1 kΩ | near 0: a bridge at J1 |

## First power

3. **5 V alone.** Plug the pigtail into J1. Find its wires for pins 4 (+5 V) and 5 (GND) with the meter:
   to D1's banded end and to TP2, below 1 Ω each. The colours differ between cables. Keep the other six
   wires apart. Supply plus to pin 4, minus to pin 5, set to **5.0 V** first, limit 0.05 A, output on.
   - TP1 reads 3.2 to 3.4 V, J1's green LED is lit, and under 0.04 A flows (calculated).
   - MISO+ to MISO- (pins 3 and 6) reads above 2 V: no clock and no select give a HIGH.
   - The supply at its limit: off, back to step 2. TP1 missing: check U4 and D1. LED dark but TP1 right:
     check R5 and J1's pins 9 and 10. MISO wrong: check U2 and U3.
   - Then switch off, and take the pigtail off. **Mark its wires 4 and 5.**
4. **The port, before the cable.** On Slice_STPC, switched off, no driver module fitted and J1 (its motor
   supply) empty. Switch it on (12 V, then USB) with nothing in ENC0: both ends of its F1 read 4.9 to 5.1
   V. Switch off, put the **pigtail** into ENC0, its bare ends apart, and switch on: its wire 4 reads 4.7
   to 5.1 V against its wire 5, and no other wire reads above 5.1 V or below 0 V. Any other reading: do
   not connect the encoder. Switch off, and take the pigtail out.
   - Check the 1 m cable with the meter, **all eight contacts**: each to the same number at the other
     end, under 2 Ω, and 4 to 5 open. If 1 goes to 3, it is a crossover cable; if 1 goes to 8, it is
     reversed. Throw either away: the first sets two outputs against each other, the second puts the 5 V
     on in reverse.

## The angle

5. Plug the cable into ENC0 and into J1. Switch Slice_STPC on: the green LED is lit, and TP1 reads 3.2 to
   3.4 V. Give these lines to MicroPython's prompt: Ctrl-E, paste, Ctrl-D. They clock slowly, 100 kHz,
   which is far below the [limit](../README.md#spi-clock).

   ```python
   from machine import Pin, SoftSPI
   a = [Pin(g, Pin.OUT, value=0) for g in (16, 17, 18)]
   sel = Pin(19, Pin.OUT, value=1)
   spi = SoftSPI(baudrate=100000, polarity=0, phase=1, sck=Pin(2), mosi=Pin(7), miso=Pin(4))
   def rd(cmd=0xFFFF):
       b = bytearray(2); sel.off(); spi.write_readinto(cmd.to_bytes(2, "big"), b); sel.on()
       return b[0] << 8 | b[1]
   def angle():
       rd(); v = rd()
       print(hex(v), "error" if v & 0x4000 or bin(v).count("1") & 1 else (v & 0x3FFF) * 360 / 16384)
   ```

6. **It answers.** Hold the magnet about 1 mm over U1, its face flat, on the centre. `angle()` gives a
   number, not `error`, and not `0x0`. Turn the magnet by a quarter: the number changes by about 90 (or
   270 the other way, where it passes 360), always in the same direction. Turn it round once: it goes
   through the whole range. Take the magnet away: the numbers jump or freeze, **without an error**. That
   is why the firmware needs more checks.
   - `0xffff`: no answer. Check the cable, U3 and U2. Always `0x0`: check pins 1 to 3 of the cable.
   - The same number wherever the magnet points: check that it is magnetised across, not through, its
     thickness. A compass needle shows it.
7. **Unplugged.** Switch off, take the cable out of J1, switch on, type the lines again: `angle()` shows
   `0xffff` and `error`. Then switch off and plug it in again. If it shows an angle: it reads another
   port, or the lines are wrong.

## On the motor

8. **The magnet's field.** Switch off. Solder two thin wires, each with a pin at its other end, to TP3
   (MOSI) and TP2 (GND): they are on the motor's side, so before mounting. Fit the magnet with its spacer
   on the motor's shaft and the board on the motor, as the [README](../README.md#magnet-and-mounting)
   says. Change the motor's rear screws **one at a time**: they hold the motor together. The motor's
   wires are open: it is not driven here. **No driver module is on Slice_STPC, and its J1 is empty.** In
   its MOTOR 0 socket, TP3's wire goes into the 4th hole of the row with "DIR", counted from the end
   across from "VM", which is GPIO7 through the bridge as delivered; TP2's into the hole across from
   "DIR" (GND). Switch on and type the lines.
   - `rd(0xFFFC); d = rd(); print(d & 255, d >> 8 & 15)`: the first number is AGC, well away from 0 and
     255. The second is 1: ready, with no magnet fault. With 5 the field is too strong, with 9 too weak:
     change the gap and read again. 0: not ready, read again. 2 or 3: the sensor's calculation overflows;
     centre the magnet.
   - Turn the shaft by hand, slowly, one full turn: AGC stays away from both ends, and `angle()` follows.
   - Switch off, take the board off the motor, and **take both wires off again.** The cable cannot show
     this later, so write AGC down. After the last mounting, step 6's turn by hand once more.

**A board that passes this page is still not ready for** closing the loop: the clock at 1 MHz and above,
a cable beside a running motor ([Slice_STPC#30](https://github.com/feastorg/Slice_STPC/issues/30)), the
heat of the motor, and the accuracy of the angle are not tested.

## Results

| What | Expected | Read | Date |
| --- | --- | --- | --- |
| Board number, magnet, cable, instruments | | | |
| 3: TP1 / supply current | 3.2 to 3.4 V / under 0.04 A | | |
| 5: TP1 on the 1 m cable | 3.2 to 3.4 V | | |
| 6: change for a quarter turn | about 90, or 270 | | |
| 7: unplugged | `0xffff`, `error` | | |
| 8: AGC, lowest and highest over a turn | away from 0 and 255 | | |
| 8: gap, spacer | 1.0 to 1.5 mm, 3 mm or more | | |
