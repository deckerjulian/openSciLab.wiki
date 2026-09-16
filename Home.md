# PiPiLogicAnalyzer

Software and firmware for the RP2040/RP2350 based logic analyzer of
[gusmanb](https://github.com/gusmanb/logicanalyzer): a Qt application for Windows, macOS and
Linux with sigrok protocol decoders, captures across up to five cascaded boards and a C64/6502
bus decoder that disassembles the captured code.

![The main window with a decoded C64 capture](https://raw.githubusercontent.com/wiki/deckerjulian/PiPiLogicAnalyzer/images/main-window.png)

## In three steps

1. **[Install](Installation)** the application (ready-to-run build or from source).
2. **[Flash the firmware](Firmware)** onto your Pico — *Device → Install or update firmware…*
   does it for you.
3. **[Record your first capture](First-capture)** with *Capture → New capture* (`F5`).

No hardware at hand? *Capture → Simulated capture…* generates test signals, and
`examples/c64-demo.lac` in the repository is a complete C64 capture to play with.

## Pages

| Page | What it covers |
| --- | --- |
| [Installation](Installation) | Downloads, running from source, Linux permissions |
| [Firmware](Firmware) | Flashing, versions, supported boards, self-test |
| [First capture](First-capture) | Channels, sampling rate, triggers, navigating the waveform |
| [Protocol decoders](Protocol-decoders) | Adding decoders, reading annotations, the list window |
| [The C64 bus](C64-bus) | Wiring at the expansion port, the profile, disassembly |
| [Multiple boards](Multi-device-sets) | Cascading 2 to 5 boards, triggering, alignment |
| [Profiles and files](Profiles-and-files) | Profiles, `.lac`, CSV and VCD export, regions |
| [Troubleshooting](Troubleshooting) | Device not found, trigger never fires, unstable values |

## Before you connect anything

The inputs of the boards tolerate **3.3 V**. A 5 V system such as a Commodore 64 needs a level
shifter or a divider — on the trigger input as well. The *Turbo* firmware images overclock the
board beyond its specification, and protocol decoders are Python files that are executed: only add
decoders you trust.

This is a hobby project, not affiliated with Raspberry Pi Ltd or with Agustín Giménez Bernad
(gusmanb). It comes without any warranty; see the
[disclaimer](https://github.com/deckerjulian/PiPiLogicAnalyzer#disclaimer).

## Credits

The hardware, the capture firmware and the original software are the work of **Agustín Giménez
Bernad (gusmanb)**, shared under the GPL. This project builds on his version 6.5. The protocol
decoders come from [sigrok](https://sigrok.org).
