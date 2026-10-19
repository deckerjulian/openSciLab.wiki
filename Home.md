# openSciLab

**openSciLab** is an open measurement and control lab: connect several instruments at once,
capture, process, check and generate signals in flows, operate them from panels, write reports,
draw circuits and simulate them live - and try all of it with simulated instruments before any
hardware is connected. It grew out of *PiPiLogicAnalyzer*, a logic analyzer for Raspberry Pi Pico
boards, which is still there as the data view of the lab. Windows, macOS and Linux; GPL-3.0.

![The start page](https://raw.githubusercontent.com/wiki/deckerjulian/openSciLab/images/start-page.png)

> **This is a beta (0.1).** Every function works with the simulators and is covered by automated
> tests. On real hardware it has been tried on a Pico 2, a Pico W, an Arduino Mega 2560, a Rigol
> DHO924S and a DSLogic U2Pro16; the Arduino firmware on the other boards has not been checked on
> real hardware yet. Please report what works on your hardware and what does not.

## Start here

1. **[Install](Installation)** openSciLab (a ready-to-run build, or from source).
2. **[Get started](Getting-started)**: the start page, the example projects and a first
   measurement - with a simulator, no hardware needed.
3. **[Connect your devices](Devices)** and, for a Pico or an Arduino, **[install the firmware](Firmware)**
   from the application.

## The guide

| Page | What it covers |
| --- | --- |
| [Installation](Installation) | Downloads, first start on Windows, macOS and Linux, what the applications bring (the typeface, the tools of Circuits), running from source |
| [Getting started](Getting-started) | The window, the start page and the examples, projects, a first measurement, settings |
| [Devices](Devices) | The device list, the document of a device, supported devices and what each can do |
| [Firmware](Firmware) | The Pico and Arduino firmware: boards, installing and updating it, self-test |
| [Data view](Data-view) | The logic analyzer: capture settings, triggers, streams, analysis, editing, profiles |
| [Protocol decoders](Protocol-decoders) | Decoding UART, SPI, I²C and 130 more; your own decoders |
| [Flows](Flows) | The flow editor, running flows in real and virtual time, debugging, subflows |
| [Nodes](Nodes) | The node families and what they are for |
| [Panels and reports](Panels-and-reports) | Panels for a flow; HTML and PDF reports with checks |
| [Circuits](Circuits) | Drawing circuits and simulating them live, analyses, Arduinos running their firmware, the circuit as a device |
| [Time and synchronization](Time-and-synchronization) | Samples of several instruments on one time axis |
| [Simulators](Simulators) | The simulated instruments, their signals, wires, faults and limits |
| [Remote devices](Remote-devices) | Measuring devices on other computers, over the network |
| [Scripting](Scripting) | The command line and the Python API |
| [Files](Files) | Capture files, export, projects and their folders |
| [Multiple boards](Multi-device-sets) | 2 to 5 Pico boards as one analyzer |
| [DreamSourceLab DSLogic](DSLogic) | The DSLogic analyzers (experimental) |
| [The C64 bus](C64-bus) | Capturing a Commodore 64 at the expansion port, disassembly |
| [Writing drivers](Writing-drivers) | Adding a device, as a plugin or built in; plugins with sections and documents of their own |
| [Troubleshooting](Troubleshooting) | When something does not work |

The reference documentation lives in the repository:
[docs/](https://github.com/deckerjulian/openSciLab/tree/main/docs) (flows and every node, command
line, simulators, timing, remote devices, drivers and plugins, protocols, circuits, the design
rules) and
[firmware/README.md](https://github.com/deckerjulian/openSciLab/blob/main/firmware/README.md).
What changed is in the [changelog](https://github.com/deckerjulian/openSciLab/blob/main/CHANGELOG.md).

## Before you connect anything

* The inputs of the Pico boards tolerate **3.3 V**. A 5 V system such as a Commodore 64 needs a
  level shifter or a divider - on the trigger input as well.
* Flows, panels and circuits (with a *device output*) switch real outputs. Check what a flow or a
  circuit drives before you run it on hardware; *All outputs safe* in the document of a device and
  the watchdog of the firmware release the outputs.
* The *Turbo* Pico images overclock the board beyond its specification.
* Protocol decoders, driver plugins and Python nodes are code that is executed: only use those from
  sources you trust.

This is a hobby project, not affiliated with Raspberry Pi Ltd, Arduino, DreamSourceLab, RIGOL or
Agustín Giménez Bernad (gusmanb). It comes without any warranty; see the
[disclaimer](https://github.com/deckerjulian/openSciLab#disclaimer).

## Credits

The Pico logic analyzer hardware, its capture firmware and the original software are the work of
**Agustín Giménez Bernad ([gusmanb](https://github.com/gusmanb/logicanalyzer))**, shared under the
GPL; this project started from his version 6.5. The protocol decoders come from
[sigrok](https://sigrok.org). *Circuits* simulates with [ngspice](https://ngspice.sourceforge.io),
emulates microcontrollers with [simavr](https://github.com/buserror/simavr) and draws from
[KiCad](https://www.kicad.org)'s symbol libraries; the applications bring ngspice and simavr with
their licenses, KiCad's symbols are installed from KiCad's archive when first needed. The typeface is
[Inter Tight](https://fonts.google.com/specimen/Inter+Tight) (SIL Open Font License), bundled with
openSciLab.
