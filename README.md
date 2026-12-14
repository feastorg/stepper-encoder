# stepper-encoder

A magnetic encoder that mounts on the back of a dual-shaft NEMA17 or NEMA23 stepper motor and
reports the shaft's absolute angle to [Slice_STPC](https://github.com/feastorg/Slice_STPC), which
closes the loop.

**Status:** concept. Design tracked in this repository's issues.

## Design

- Sensor: AS5047P (14-bit absolute, SPI) over a diametric magnet on the rear shaft.
- Link: RS-422 over one shielded Cat5e cable with RJ45. 5 V arrives on one pair and is regulated
  to 3.3 V on the module. Carrying SCK, CS and MISO with MOSI held high reads only the angle
  register; carrying MOSI too allows the magnet diagnostics (DIAAGC). The choice is open in #2.
- Mount: on two of the motor's own screws with spacers per motor size; the magnet sits in a
  press-fit holder, centred by a jig.
- The driver stays on the Slice; this board carries no motor power.

Single-shaft motors run open-loop on STPC.

## History: the stepper card (tag `card-r0`)

This repository first held `stepper_card`, a DRV8825 driver on a PCIe x1 edge card for STPC r1.
It was retired in December 2026 before it was built:

- It stood about 54 mm above its socket, more than any Slice case allows.
- V3P3OUT had no bypass capacitor (the DRV8825 datasheet asks for 0.47 uF).
- The 0.1 ohm sense resistors were 0603: at 1.5-2 A full scale they dissipate 0.11-0.4 W,
  depending on step mode, against 0.1 W for a standard 0603 resistor.
- The VREF pot spanned 0-3.3 V, a setting of up to 6.6 A.
- nENBL was not connected, so firmware could not release the motor.

Tag `card-r0` marks the design. Its KiCad files stay in `stepper_card/` until the encoder
design replaces them.
