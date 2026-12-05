# ENE SMBus Device Captures

Verified register captures for ENE SMBus (ASUS Aura) RGB controllers.  All
values below were read back from the SMBus register file itself, so they
describe the endpoint rather than what one tool happens to send.

## ASUS ROG Strix B360-H Gaming, `AUMA0-E8K4-0101`

Captured on Linux with the `i2c-nct6793` driver.  The Super I/O exports the bus
as `SMBus NCT6796D adapter at 0b00` and the RGB controller answers at SMBus
slave address `0x40`.  Registers are 16-bit, selected with command `0x00`,
written one byte at a time with command `0x01` and read with command `0x81`.

| Register | Meaning |
| -------- | ------- |
| `0x1000`–`0x100F` | ASCII device name, `AUMA0-E8K4-0101` here |
| `0x8000` | direct-mode colour entries |
| `0x8010` | effect-mode colour entries |
| `0x8020` | `1` selects software (direct) frames, `0` selects a hardware effect |
| `0x8021` | effect mode: `0` off, `1` static, `2` breathing, `4` spectrum cycle |
| `0x8023` | direction / speed, tracks the mode value |
| `0x80A0` | commit buffered changes, `0x01` and `0xAA` are both accepted, reads back `0x00` |
| `0x80C1` | controller active flag, reads `0x01` |

Colour entries are three bytes per LED in **R, B, G** order, so the green byte of
LED `n` is at `colour_register + 3 * n + 2`.  The direct region ends where the
effect register begins at `0x8010`, and the effect register ends where the mode
flags begin at `0x8020`, so each region is 16 bytes: five entries plus a spare
byte.

### Lighting configuration

The configuration table at `0x1C00` reads:

```
03 01 01 01 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 04 00 00 00 00 00 00 00 91 00 00 00 00
```

`0x1C02` is the LED count, `1`, and `0x1C03` is the zone count, `1`.  The V1
channel byte at `0x1C13` is `0x04`.  The `Aura RGB Strip Header` therefore
reports a single zone holding a single LED, so OpenRGB shows one zone named
`Unknown` and Direct mode programs one colour for the whole strip.

Two things remain open on this endpoint:

* The channel byte `0x04` is outside the `ENE_LED_CHANNEL_*` range (`0x82`
  to `0x91`) in `ENESMBusController.h`, so the zone has no name.  It is
  unknown whether `0x04` names a channel in this family or means something
  else.
* The device name is shared with other boards, so a device-name match alone
  does not say how many LEDs a given endpoint has.
