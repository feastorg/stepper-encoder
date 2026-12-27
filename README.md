# stepper-encoder

A magnetic encoder that mounts on the back of a dual-shaft NEMA17 stepper motor and reports the
shaft's absolute angle to [Slice_STPC](https://github.com/feastorg/Slice_STPC), which closes the
loop. A NEMA23 takes the same board on an adapter plate.

**Board:** KiCad project in [`hardware/`](hardware/) · 42 x 48.25 mm, two layers, parts for JLC on
one side · details in [`grain.yaml`](grain.yaml)

## Status

- Revision: r1. Not yet ordered, built or tested. The first steps are in the
  [first power-up](docs/testing.md).
- The magnet holder, spacers and centring jig are in
  [#3](https://github.com/feastorg/stepper-encoder/issues/3).

## Design

- **Sensor:** U1, AS5047P, 14-bit absolute angle over SPI. It runs in its 3.3 V mode: VDD and
  VDD3V3 are tied together with 100 nF beside them.
- **Angle only:** MOSI is held high, so every frame is `0xFFFF`: read ANGLECOM, with even parity.
  The magnet diagnostics (DIAAGC) cannot be read over the cable. At the bench, a tool can drive
  MOSI at test pad TP3.
- **Link:** RS-422. U2 receives SCK and drives MISO; U3 receives CS. Both are THVD1451, rated for
  18 kV contact discharge (IEC 61000-4-2) on the bus pins, with receivers that read high on an
  open, shorted or idle pair.
- **Termination:** R1 and R2, 120 ohm, on SCK and CS here. STPC has the 120 ohm on MISO.
- **Idle level:** U1 releases MISO while CS is high, and R3 then holds it high.
- **Supply:** 5 V from the cable. D1 clamps it, and U4 (MCP1703A, 16 V input) makes 3.3 V.
- **Shield:** grounded at STPC only. C6, 1 nF 2 kV, takes a discharge on the shell to GND here.
- J1's green LED shows 3.3 V.
- The board carries no motor power.

## J1 pinout

The same jack and pin numbers as STPC's J7-J10. Use a straight shielded Cat5e cable.

| Pin | Signal | Direction |
| --- | --- | --- |
| 1, 2 | SCK+, SCK- | from STPC |
| 3, 6 | MISO+, MISO- | to STPC |
| 4 | +5 V | from STPC, through its 0.2 A PTC |
| 5 | GND | |
| 7, 8 | CS+, CS- | from STPC |
| shell | cable shield | GND at STPC |

**It is not an Ethernet port.** Never plug it into a network. A 24 to 48 V passive PoE supply
exceeds the ratings of U3 and STPC's CS driver, and will probably destroy them.

**Never plug in a CAN fieldbus cable either.**
[can-nano-shield-fieldbus](https://github.com/feastorg/can-nano-shield-fieldbus) has the same jack,
with its supply on pin 8, up to 24 V. That pin is CS- here: U3 is rated for 18 V, and R2 would take
4.8 W. Label the encoder cable at both ends.

## SPI clock

The AS5047P uses SPI mode 1: it shifts MISO out on the rising edge of SCK, and STPC samples it on
the falling edge. So SCK out and MISO back must fit in half a clock period. The worst case for
1 m of cable, from the datasheets' maximum values:

| Step | Part | ns |
| --- | --- | --- |
| 3.3 V to 5 V | STPC U13, SN74LVC8T245 | 4.4 |
| SCK driver | STPC U6, AM26C31 | 12 |
| Cable out, 1 m | Cat5e, 5.4 ns/m | 5.4 |
| SCK receiver | U2, THVD1451 | 40 |
| SCK to MISO valid | U1, AS5047P | 51 |
| MISO driver | U2, THVD1451 | 20 |
| Cable back, 1 m | Cat5e, 5.4 ns/m | 5.4 |
| MISO receiver | STPC U8, AM26LV32E | 26 |
| Port multiplexer | STPC U10, 74HC151 at 3.3 V | 126 |
| **Total** | | **290** |

- **1 MHz:** half a period is 500 ns, which leaves 210 ns. Start here, as STPC's README says.
- **1.6 MHz** is the limit for sampling on the falling edge, with 20 ns left for the Pico.
- **Above that**, the Pico must sample late, which its PIO can do. This board's own share is
  111 ns; STPC's 74HC151 is the largest single delay.
- **Cable length:** each metre adds 10.8 ns. At 1 MHz the timing alone allows more than 15 m, but
  the supply drop and noise are not checked past 1 m. **Use 1 m or less until the bench test,
  [Slice_STPC#30](https://github.com/feastorg/Slice_STPC/issues/30), is done.**

The 74HC151 figure is interpolated between its 2 V and 4.5 V limits at 85 °C. The cable figure is
Cat5e's usual maximum of about 540 ns per 100 m.

## Firmware notes

- Wait 10 ms after power-up for the first valid angle, and discard the first frame: each frame
  returns the answer to the one before it.
- After selecting the port, wait 600 ns before the first SCK edge. The AS5047P needs 350 ns from
  CS low, and STPC's 74HC138 delays CS but not SCK.
- Keep CS low for at least half a clock period after the last falling edge of SCK, then high for
  at least 350 ns.
- Check the even parity, and reject a frame with bit 14 (EF, the error flag) set. An unplugged
  port reads `0xFFFF`, which passes parity but has EF set. So does a swapped MISO pair: it inverts
  every bit, EF too.
- **Some faults pass both checks.** `0x0000` has valid parity and EF clear, and reads as angle 0. MISO+
  shorted to GND, or an open SCK wire, can give it, or freeze any other frame. A weak or lost magnet
  sets MAGL in DIAAGC, which the cable cannot read, and not EF. The angle may then be noise.
- **So firmware must refuse more:** discard `0x0000`, stop on a run of identical frames while the
  motor is commanded to move, and stop when the angle does not follow the steps. The rules and
  their starting values are in
  [Slice_STPC's README](https://github.com/feastorg/Slice_STPC#encoders-limits-and-aux-header).

## Magnet and mounting

- The shaft axis is the centre of U1. It is marked with a cross on the outer side. U1 faces the
  motor.
- **Magnet:** diametric NdFeB, grade N35SH (150 °C). Take **6 x 2.5 mm first**: at 1.0 to 1.5 mm it
  gives more field than 8 x 3 mm.
- **At least 3 mm of non-magnetic material between the magnet and the shaft's end:** plastic, brass or
  aluminium. The motor's steel shaft draws the field away from U1.
- **Air gap:** 1.0 to 1.5 mm from the magnet's face to the top of U1. The AS5047P needs 35 to
  70 mT at its die. I calculate, for a remanence of 1.17 T at 25 °C and no steel nearby:

| Gap | 8 x 3 mm | 6 x 2.5 mm |
| --- | --- | --- |
| 1.0 mm | 45 mT | 59 mT |
| 1.5 mm | 41 mT | 47 mT |
| 2.0 mm | 35 mT | 37 mT |

- **With a steel shaft** of 5 mm (NEMA17) behind the magnet, at a gap of 1.5 mm:

| Non-magnetic material | 6 x 2.5 mm | hot | 8 x 3 mm | hot |
| --- | --- | --- | --- | --- |
| none | 40.6 mT | 35.6 mT | 35.7 mT | 32.1 mT |
| 1 mm | 44.9 mT | 39.4 mT | 38.5 mT | 34.5 mT |
| 2 mm | 46.4 mT | 40.6 mT | 39.7 mT | 35.5 mT |
| **3 mm** | 46.9 mT | 41.0 mT | 40.1 mT | 35.9 mT |

  "Hot" is 100 °C with the die 0.1 mm deeper, its tolerance. A 6.35 or 8 mm shaft (NEMA23) takes more
  without the spacer, down to 32 mT for the 6 x 2.5 mm magnet, and under 1 mT more with 3 mm. The model
  is a magnet in line with a steel cylinder, solved numerically. It leaves out the motor's own steel
  and magnets, and nothing is measured.
- **At the first assembly, read DIAAGC through TP3 and write down AGC.** MAGL and MAGH must be 0, and
  AGC well away from 255, where the field is too weak. The cable cannot show this later. Leave the
  encoder on Slice_STPC, wire a 3.3 V SPI data output of its Pico to TP3 and GND to TP2, and send the
  read command for 0x3FFC with even parity. The answer comes in the next frame.
- A stronger grade with the 6 mm magnet needs a gap of at least 1.25 mm: at 1.0 mm I calculate
  66 mT for a remanence of 1.32 T, and 70 mT, the limit, at about 1.38 T.
- A hot magnet is weaker, by about 8 % at 100 °C. That leaves 37 mT for the 8 x 3 mm magnet at
  1.5 mm, but too little at 2.0 mm.
- **Centring:** within 0.5 mm. There the datasheet's error grows from 0.8 to 1.2 degrees.
- **Board height:** U1 is at most 1.2 mm tall, so the magnet's face sits 2.2 to 2.7 mm from the
  board. With the 6 x 2.5 mm magnet and 3 mm behind it, the shaft's end is 7.7 to 8.2 mm from the
  board. Within 9 mm of the axis no other part is taller than 1.5 mm.
- **Holes:** four, 3.2 mm, on NEMA17's 31 mm square, for M3 screws in place of the
  motor's own, longer by the spacer and the board. Two are enough.
- **Spacers and washers:** at most 6 mm across. The ground pour stops 3.5 mm from each hole's
  centre, so nothing on the motor's frame rests on it. A standard 7 mm M3 washer is too wide.
- The jack side reaches 6 mm past a 42 mm motor, with the plug beyond that. Turn the board so that
  it clears the motor's leads.
- **NEMA23:** the rear screws have no standard pattern, so an adapter plate carries the 31 mm
  square.
- **Temperature:** at most 70 °C around the board. U4 can lose 0.105 W, which is 35 °C over
  ambient at its 336 °C/W, so it stays near 105 °C against its 125 °C limit. The jack is rated
  85 °C. A motor case can reach 80 to 100 °C, so make the spacers from a material that takes the
  heat and insulates.

## Assembly

- 17 fitted parts: JLC places 16, all on the motor side, and J1 is soldered by hand on the outer
  side.
- Snap the JLC panel's rails off and sand the edge before soldering J1, which overhangs it by
  0.5 mm.
- D1's pads are 0.57 mm from J1's pins 10 and 11, which are soldered on D1's side. Use a fine tip
  and look for a bridge there.
- The MPN and LCSC numbers are in the schematic.

## History: the stepper card (tag `card-r0`)

This repository first held `stepper_card`, a DRV8825 driver on a PCIe x1 edge card for STPC r1.
It was retired in December 2026 before it was built:

- It stood about 54 mm above its socket, more than any Slice case allows.
- V3P3OUT had no bypass capacitor (the DRV8825 datasheet asks for 0.47 uF).
- The 0.1 ohm sense resistors were 0603: at a typical 1.5-2 A setting each dissipates from
  0.11 W (microstepping at 1.5 A) to 0.4 W (holding a phase at its full 2 A), against 0.1 W for
  a standard 0603 resistor.
- The VREF pot spanned 0-3.3 V, a setting of up to 6.6 A.
- nENBL was not connected, so firmware could not release the motor.

Its KiCad files are at tag `card-r0`.

## License

Hardware under CERN-OHL-S-2.0, software under GPL-3.0-or-later: see [LICENSING.md](LICENSING.md).
