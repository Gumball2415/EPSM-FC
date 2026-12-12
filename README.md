# EPSM-FC

Expansion Port Sound Module for FC.

<img src="EPSM YMF288 Modular Famicom Horizontal/docs/EPSM YMF288 Modular Famicom Horizontal.png" style="max-width:80%;" />

## About

This repository is a work in progress!!

This is a version of the EPSM ported for use with FC.

## NES EPSM

[The original EPSM](https://github.com/Perkka2/EPSM/) functions by working with
the signals available on the [unused expansion port on the 
NES](https://www.nesdev.org/wiki/Expansion_port#NES), including `OUT1`, `EXP1`, 
`EXP3`, `EXP4`, `EXP7`, and `EXP8`.

`OUT1` is used for
[universal access](https://www.nesdev.org/wiki/Expansion_Port_Sound_Module#Universal_access)
mapping, where it latches 10 bits of information (2 bits address, 8 bits data)
through the data bus by the rising and falling edges of `OUT1`. The benefit of
this universal access is that it can be used to access the EPSM without any
additional mapping hardware.


The `EXP` pins are used for
[mapper-specific access](https://www.nesdev.org/wiki/Expansion_Port_Sound_Module#Mapper-specific_access)
mapping, where a cartridge can simply connect control signals to the `EXP` pins
available to the 72-pin cartridge as follows:

```_
EXP1 = YMF288 /CE1
EXP3 = YMF288 /CE2
EXP8 = YMF288 +CE3
EXP4 = YMF288 A1
EXP7 = YMF288 A0
```

## Porting to the FC

The difficulty with the FC version is that it no longer has access to the
mentioned extra control signals on the NES expansion port, namely, `OUT1`,
`CPU_A15`, and all the `EXP` pins. `CPU_A15` is planned to be used for an
alternative write access, which is still not yet implemented.

While `CPU_A15` can be resolved with `/ROMSEL`, the FC does not have the EXP 
pins present on the cartridge slot. This is resolved by fixing the mapper access 
to the standard `$401C`-`$401F` mapping:

```_
YMF288 /CE1 = GND
YMF288 /CE2 = $401C-$401F write /CE
YMF288 +CE3 = VCC
YMF288 A1   = CPU_A1
YMF288 A0   = CPU_A0
```

`OUT1` is simulated by latching on `$4016.1` writes:

```_
                  74LVC1G373
                 +----------+
B_CPU_D1 --------| D      Q |-- OUT1
                 |          |
$4016 Write CE --| CLK  \OE |-- GND
                 +----------+
```

<img src="EPSM-FC Decoder Daughterboard/docs/EPSM-FC Decoder Daughterboard.png" style="max-width:80%;" />

In order to work with a larger range of 5V discrete logic, the cartridge and
data buses are buffered with 74HCT541s, primarily to make the signals compatible
with HC discrete logic as well.

<img src="EPSM-FC DAC-Amplifier Daughterboard/docs/EPSM-FC DAC-Amplifier Daughterboard.png" style="max-width:80%;" />

Stereo EPSM audio is mixed with the cartridge's pin 46 audio (L+Cart, R+Cart),
outputting to a switched TRS 3.5mm jack, and then mixed back to mono before
going back to the console.

Level mixing of the YMF288 is such that a single SSG channel's full volume
output must be at the same level as the 2A03's single pulse channel full
volume output.

## License

This design is licensed under the TAPR Open Hardware License.\
For resale, please contact Pierre Althinsson (Perkka).

Original EPSM is Copyright (C) 2021-2025 Pierre Althinson.\
EPSM-FC is Copyright (C) 2022-2025 Persune.

## Usage

- [NESDev wiki](https://www.nesdev.org/wiki/Expansion_Port_Sound_Module)
- Also see [the original EPSM repo](https://github.com/Perkka2/EPSM/)
