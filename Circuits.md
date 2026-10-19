# Circuits

*Circuits* is the section of openSciLab where circuits are drawn and simulated: analog, digital and
RF circuits, and Arduinos running their firmware. While a circuit runs, probes show their voltages
on the schematic, LEDs light, switches and knobs can be operated, and the probes are the channels
of a device that the data view captures and flows measure. Operating point, DC and AC sweeps,
transients, noise and S-parameters are computed on request. This page covers drawing, running,
the analyses, microcontrollers, pins of connected devices and the tools Circuits needs; the
reference is [docs/circuits.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/circuits.md).

The simulation is done by [ngspice](https://ngspice.sourceforge.io), the microcontrollers are
emulated by [simavr](https://github.com/buserror/simavr). The applications bring both; a source
installation installs them when they are first needed, see [The tools](#the-tools).

Shortcuts are written with `Ctrl`; on macOS that is `Cmd`.

## Opening a circuit

* **The section:** the *Circuits* entry of the activity bar (`Ctrl+Shift+C`). It has three parts:
  *Circuits* (the circuits of the project; *+* makes a new one), *Components* (the catalog) and
  *Running* (the circuits that run now; a click shows one).
* **A new circuit:** *File → New → Circuit*, or *+* in the *Circuits* part.
* **A file:** a circuit is a `*.circuit.yaml` file; in a project it lives in the folder
  `circuits/`.
* **An example:** *Examples → Circuits*, see [Examples](#examples).

## The parts of the window

| Part | What it holds |
| --- | --- |
| Tool bar | the views *Schematic*, *Netlist*, *Results*; *Select*, *Wire*, *Net label*, *Add component...*, *Ground*, *Supply*, *Probe*, *Rotate*, *Mirror*, *Delete*, *Group*, *Fit*, *Current*; the *Speed* slider |
| Schematic | the circuit, with the values of the probes while it runs |
| Below the schematic | the serial monitor of a microcontroller and the screens of the oscilloscopes, as tabs |
| Inspector (right) | the selected component, wire, label or group; with nothing selected, the circuit: its settings, model libraries and analyses |
| Banner | what goes on or what went wrong: a tool being installed, a circuit that cannot be simulated, a run that stopped |

While a circuit is the active document, the menu bar has the menu *Circuit*: the tools of the
tool bar, *Probe*, *Rotate*, *Mirror*, *Delete*, *Copy*, *Cut*, *Paste*, *Select all*, *Group*,
*Ungroup*, *Analyses* (one entry per analysis) and *View* (*Schematic*, *Netlist*, *Results*,
*Current*). The *File* menu has *Export netlist...* and *Export results as CSV...*.

*Netlist* shows the SPICE netlist the circuit gives - what ngspice actually simulates.

## Drawing

### Placing components

* Drag a component from the catalog (*Components* in the section) onto the circuit, or
  double-click it.
* **Type its name on the canvas:** any letter opens the search of the catalog at once (also
  *Add component...*, `Ctrl+Shift+A`).

The component follows the pointer until it is clicked down: `R` rotates it, `X` mirrors it, with
`Shift` another one is placed after it.

### On the canvas

| Key or gesture | What it does |
| --- | --- |
| press on a pin, or `Shift+W` | draws a wire: click its corners, click a pin or a wire, or double-click to end it; `/` turns the corner the other way; `Esc` stops |
| `Shift+L` | a net label: labels of the same name are one net, the wires between them are not needed |
| `Shift+G` | a ground |
| `Shift+P` | a voltage probe (the other probes are in the *Probe* button of the tool bar) |
| `R`, `X`, `Delete` | rotate, mirror, delete the selection (with nothing selected, `R` and `X` are typed into the search) |
| drag | moves the selection |
| `Ctrl+G`, `Ctrl+Shift+G` | puts the selection into a group, takes a group apart |
| `Ctrl+C`, `Ctrl+X`, `Ctrl+V` | copy, cut, paste - comments and groups come along |
| wheel, pinch, two fingers, middle button | zoom and move, as in the flow editor |

The tools stay in the tool bar and the *Circuit* menu, so nothing has to be learned by key.
*Supply* places a supply rail (`VCC`, with its voltage).

**Moving keeps connections.** While components are dragged, their wires grow along, wires between
moved components move with them, and a pin that touched the middle of a wire, another pin or a
label gets a new piece of wire from where it was.

### Comments and groups

A component, a wire or a net label can carry a **comment** (in its inspector): a note shown beside
it on the schematic, in italics.

A **group** gathers components, wires and labels that belong together - a block such as
"Positive rail" - in a dashed frame with its name and comment above. Select them, press
`Ctrl+G`. A click on the frame or its title selects the group; its inspector has the name, the
comment, an optional light background colour (blue, green, yellow, red, purple or gray) and
*Ungroup*. Dragging the frame moves all its members and their wires; *Rotate* and *Mirror* on a
frame turn its components. *Delete* on a frame asks whether the members go too or only the frame.

### Values and problems

The inspector shows the selected component: its reference, its parameters with their units, how it
is simulated, and for a component with several units (a dual op-amp, a 7400) which unit it is.
Values are written as in SPICE or on a component: `10k`, `4.7 uF`, `4k7`, `1meg`; a value that is not one
is said under its field.

The schematic shows what is wrong where it is:

* pins that are not connected are red,
* a component whose pins are all on one net (a wire runs through it) is said to be shorted,
* a component that cannot be simulated has a dashed frame,
* a probe whose name another net already has keeps its name, and its net gets one of its own.

## The catalog

The catalog holds about 23 000 components, searched at once, with a preview of each. *Simulated*
(on by default) shows only components that can be simulated; the list beside it chooses where they
come from: *openSciLab*, *KiCad*, *SPICE models*, *Yours* or *All sources*.

**openSciLab's own components** can all be simulated:

| Family | Components |
| --- | --- |
| Passive | resistor, capacitor, electrolytic capacitor, inductor, potentiometer, transformer, variable transformer (a variac), crystal |
| Sources | DC voltage, sine, sine reference (its RMS set by a control voltage), square (clock, PWM), pulse, triangle, piecewise linear, DC current, battery |
| Semiconductors | diode, Zener diode, LED, bridge rectifier, NPN, PNP, N- and P-channel MOSFET |
| Analog | operational amplifier, comparator, voltage regulator, 555 timer |
| Switches | switch, push button, voltage-controlled switch |
| Logic | AND, NAND, OR, NOR, XOR, inverter, buffer, D flip-flop |
| Connect, measure | ground, supply rail, terminal (a named output socket such as `OUT`, `COM`), voltage, logic and current probe, oscilloscope, net labels |
| Microcontrollers | Arduino Uno, Nano, Mega 2560 |
| Devices | device input, device output ([pins of connected devices](#pins-of-connected-devices-hardware-in-the-loop)) |
| RF | port, transmission line, attenuator |

Models are chosen by the component's value: `1N4148`, `2N3904`, `BC547B`, `IRLZ44N`, `LM358`,
`TL072`, `NE555`, `PA94` (a 900 V power op-amp) and more come with openSciLab, with typical
behaviour from their data sheets.

**KiCad's symbol libraries** are part of the catalog - those of a KiCad installation, of folders in
the settings, or, without KiCad, installed on first use. Which of KiCad's components are simulated
follows KiCad: resistors, capacitors and inductors with a value; diodes, LEDs, transistors and
MOSFETs with the model of their value or a standard one; op-amps, comparators, linear regulators
(78xx ...), the 555, switches, the gates of the 74xx and 4000 series, and the microcontrollers
openSciLab emulates. The catalog says how a component is simulated (*standard model*) or that it is only
drawn. Components with several units are placed unit by unit (`U1A`, `U1B` ...).

**SPICE models of makers** are added as model libraries - of one circuit (its inspector, *Add...*)
or of every circuit (*Settings → Circuits → Model libraries*): every `.model` and `.subckt` of
`.lib`, `.mod`, `.sub`, `.cir` and `.sp` files, used before openSciLab's own of the same name. They
are in the catalog too: diodes and transistors with their symbol, subcircuits as a box with their
pins.

**Your own components** are YAML files in the folder `circuits/library` of the settings directory:
a symbol, parameters and the netlist lines they give. The format is in
[docs/circuits.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/circuits.md#components).

## Running a circuit

**Run** (`F5`, in the header) simulates the circuit live: a transient without end, in **real
time** (the simulation keeps to the clock) or **virtual time** (as fast as it can) - *Real time |
Virtual time* beside *Run*. *Pause* (`F6`) and *Stop* (`Shift+F5`) act on it.

**Speed**, the slider in the tool bar of the circuit, sets how many simulated seconds run per
second, from 0.001× to 100×: slower to watch an edge rise or the current flow, faster for a slow
circuit. Moved while the circuit runs, it is taken at once (in real time; virtual time is as fast
as it can anyway). The computer sets the upper limit.

While the circuit runs:

* **Probes** show their name and value next to them (`C 105 mV`: the net C against ground; logic
  probes 0 or 1, current probes the current), four times a second. The tool tip of a wire or a
  label says the voltage of its net.
* **LEDs** light with their current (fully at their *Full brightness* current).
* **Switches** toggle with a click, **push buttons** are closed while held, **potentiometers**
  turn by dragging - the wiper follows the pointer along the potentiometer, whichever way it lies -
  or with the wheel. A variable transformer turns the same way.
* **A changed value** goes in at once; a changed circuit starts the simulation again, its time
  going on where it was. A probe added meanwhile gets its course from then on.
* *Results*, the entry *Live*, draws the course of the probes.
* When ngspice gives up on the circuit (a time step too small, a singular matrix) or its process
  ends, the run stops and the banner says why.

ngspice runs in a process of its own: several circuits run side by side, nothing else in
openSciLab slows them down, and a circuit that makes ngspice crash ends only that process.

### See where the current flows

*Current* in the tool bar (on by default) shows a glowing stream that flows along the wires and
through the components while the circuit runs. Its waves move in the direction of the conventional
current (from plus to minus), wider and faster the more flows, from a microampere (thin, slow) to
an ampere (wide, fast). The pins of a potentiometer, a transistor or a microcontroller show the
current into or out of each of them; a wire's tool tip says how much flows.

Wires and pins take the colour of their voltage - grey at 0 V, green the more positive, red the more
negative - and a two-pin component shows the voltage across it as a gradient from one pin to the
other.

The currents are measured by ngspice or follow from Kirchhoff's law. Measuring costs time (about a
sixth for a large circuit): switch *Current* off for the fastest run. To watch AC, lower the
*Speed* - at 50 Hz the direction changes faster than the eye follows.

### Settings of the circuit

With nothing selected, the inspector shows the settings of the circuit:

| Setting | Default | What it does |
| --- | --- | --- |
| Time step | 10 µs | the longest step of the live simulation (1 ms with microcontrollers) |
| Longest step | - | a longest step of your own (empty: ngspice decides) |
| Logic supply | 5 V | the supply of digital components and microcontrollers, the thresholds of logic channels |
| Temperature | 27 °C | the temperature of the components |
| Tolerance | 0.001 | the relative error ngspice allows per step; 0.01 runs switching circuits several times faster |
| Speed | 1 | simulated seconds per second in real time (the slider) |
| Start | settled | *settled*: from the operating point, as if it had run for long; *power on*: every capacitor empty, as when it is switched on (inrush, soft start) |

**Fast enough to run live?** ngspice computes a few ten thousand steps a second; a circuit runs in
real time when it needs fewer. Switching circuits need many - every edge takes several steps - so a
PWM of 50 kHz cannot run live, one of 500 Hz with a larger choke can. A larger *Time step* and a
*Tolerance* of 0.01 take fewer steps. An undamped LC (a diode switching off into a transformer's
leakage) takes many: an RC snubber across it helps, as in a real circuit.

## Analyses

Analyses are computed from *Circuit → Analyses*, or in the inspector of the circuit with *Compute*
(where their parameters are set too), and shown under *Results*:

| Analysis | Result |
| --- | --- |
| Operating point | the voltages and currents as a table |
| DC sweep | a chart over the swept source |
| AC sweep | magnitude (dB) and phase on a logarithmic frequency axis |
| Transient | a chart over time |
| Noise | the noise at an output net |
| S-parameters | in dB, phase and on a Smith chart |

*File → Export results as CSV...* writes the shown result as a table, S-parameters also as
Touchstone (`.s2p`). S-parameters need ngspice 44 or newer. Analyses that hang are stopped.

## Oscilloscopes

*Probe → Oscilloscope* places an oscilloscope with four channels, measured against its GND. While
the circuit runs, each channel draws its picture on the symbol and on the oscilloscope's screen
below the schematic (a double-click on the oscilloscope shows it): ten divisions of time and eight
of voltage, the trigger in the middle.

Beside the screen: *Time per division*, *Volts per division*, *Offset*, *Trigger channel*,
*Trigger level*, *Trigger edge* and *Trigger mode*, and peak to peak, mean and frequency of each
channel. These are parameters of the component, saved with the circuit and undone like any change.

* *auto*: without an edge the picture runs on; from 100 ms per division it rolls (the newest values
  come in on the right).
* *normal*: it waits for an edge.
* *roll*: it rolls at every time base.
* *Hold the picture* keeps it.

The channels of an oscilloscope are analog channels of the [circuit's device](#the-circuit-as-a-device)
too (`XSC1_CH1`, ...).

## Microcontrollers

An **Arduino Uno, Nano or Mega 2560** - or a bare ATmega of KiCad's libraries (328P, 168, 2560,
1280) - runs the firmware chosen in its inspector under *Firmware*: a `.hex` or `.elf` file.

* Arduino IDE: *Sketch → Export compiled binary*.
* PlatformIO: `.pio/build/<board>/firmware.hex`.

It is emulated cycle by cycle at 16 MHz, in lockstep with ngspice. Its pins are output stages of
the circuit: driving when the firmware makes them outputs, with their pull-up when it switches it
on, high impedance else; the inputs read their net, the analog inputs its voltage. The 5V
and 3V3 pins of an Arduino supply the circuit, its GND is the circuit's ground.

The microcontroller runs ahead of ngspice by at most the *Time step* (1 ms by default) and sees its
inputs up to a *Time step* late. Fast handshakes with the circuit - a software UART, a pulse
measured to the microsecond - want a smaller *Time step*, at the cost of speed.

The **serial monitor** below the schematic shows what the firmware sends on its serial ports
(Serial1 to Serial3 of a Mega with their name in front) and sends a line to it (*Send*, or
`Enter`). *Reset* starts the firmware again as switched on; *Clear* empties the monitor, *Follow*
scrolls along.

## Pins of connected devices (hardware in the loop)

A circuit can use the pins of the devices that are connected - a Pico, an Arduino, a DAQ, also a
simulated one ([Devices](Devices)). Both are in the *Probe* menu:

* **Device input:** a pin the device **reads**. Its level (0 V or the device's logic level) or, as
  an analog input, its voltage drives the net while the circuit runs.
* **Device output:** a pin the device **drives**. It follows the net - high above half the logic
  supply of the circuit, low below - or, as an analog output (DAC), takes its voltage.

The inspector offers the connected devices and the free pins of the chosen one that can do it; with
one device connected, *Device* can stay empty.

The values are exchanged 50 times a second, so this is for signals of a few hertz: a button on a
real board switching a simulated circuit, a simulated controller driving a real LED, relay or DAC.
Problems - a device that is not connected, a pin that cannot do it or is in use, a device that stops
answering - are shown at the component and above the schematic; the circuit runs on. When the
circuit stops, the outputs it drove are set back to safe inputs (analog outputs to 0 V). Analyses
run without the devices (a device input gives 0 V there).

## The circuit as a device

The probes of a circuit are the channels of the device `circuit:<file>`:

| Probe | Channel |
| --- | --- |
| voltage probe, terminal | an analog input (its name), and a logic channel `<name>_L` with thresholds from the logic supply |
| logic probe | a logic channel |
| current probe | an analog input in milliamperes, `<name>_mA` |
| oscilloscope | its four channels as analog inputs (`XSC1_CH1` ...) |

A running circuit is listed under *Devices* (*Circuit rc-filter (running)*); the
[data view](Data-view) captures it like any device, and [panels](Panels-and-reports) show it
through their flow. A [flow](Flows) opens a circuit by its file, also one that is not open:

```yaml
nodes:
  rc:  {type: device.device, address: "circuit:circuits/rc-filter.circuit.yaml"}
  capture: {type: device.capture, channels: [OUT_L], rate: 200 kHz, duration: 20 ms}
  frequency: {type: measure.frequency}
edges:
  - rc.device -> capture.device
  - capture.OUT_L -> frequency.in
```

In virtual time a capture of a circuit keeps to the flow's time. A `circuit:` device of a flow does
not exchange values with connected devices.

## Examples

*Examples → Circuits* (in the repository `examples/library/14-circuits`) - each a circuit and a
flow that measures it through the circuit's probes:

| Example | What it shows |
| --- | --- |
| RC low pass | the output follows the sine with less amplitude and a phase lag; AC sweep and transient under *Results* |
| Transistor switch | turn the potentiometer and the transistor switches the LED on and off |
| Inverting amplifier | an op-amp (TL072 model) on ±12 V: ten times the input, upside down; the AC sweep shows its bandwidth |
| Half adder | logic gates between switches: click the switches, SUM and CARRY follow |
| Arduino blink | an emulated Arduino Uno blinks an LED as fast as its potentiometer says, a switch holds it on; an oscilloscope and the serial monitor below the schematic |
| Hybrid AC/DC lab power supply | a set DC voltage, AC voltage or both, up to 230 V at `OUT`/`COM`, set with `RV_DC` and `RV_AC`; switching regulators for the rails, a linear power amplifier for a clean output - drawn with wires only, in framed blocks |

## The file

A circuit is a YAML file (`*.circuit.yaml`) with one line per component, wire, label and group, in
a fixed order, so a change of the circuit is a small change of the file:

```yaml
circuit: Low pass
version: 1
settings: {step: 10 us, vcc: 5 V}
components:
  V1: {type: source.sine, at: [0, 0], params: {amplitude: 1 V, frequency: 1 kHz}}
  R1: {type: resistor, at: [60, -30], params: {value: 1k}}
  C1: {type: capacitor, at: [120, 0], rotation: 90, params: {value: 159n}}
  GND1: {type: ground, at: [0, 60]}
  P1: {type: probe.v, at: [120, -30], params: {name: OUT}}
wires:
  - [[0, -30], [30, -30]]
  - {points: [[90, -30], [120, -30]], comment: to the output}
groups:
  - {name: Filter, comment: the corner at 1 kHz, color: blue, members: [R1, C1, w2]}
analyses:
  ac: {start: 10 Hz, stop: 100 kHz}
```

Every key is described in
[docs/circuits.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/circuits.md#the-file),
which also shows how to load and simulate a circuit from Python.

## The tools

Circuits uses the programs of others. **The applications bring ngspice and the AVR emulator**
(simavr) in their vendor folder, each with its license text beside it (`COPYING-ngspice`,
`COPYING-simavr`); on Windows ngspice is ngspice's own DLL package (without the GPL `table` code
model). Every release carries the sources they were built from (`simavr-<version>.tar.gz`,
`ngspice-<version>.tar.gz`). **KiCad's symbol libraries are not in the applications**: they are
installed from KiCad's archive (of a pinned version) when the catalog is first read, or read from an
installed KiCad.

A **source installation** (pip or a checkout) brings no tools. What is missing comes from the tools'
own projects onto the computer that uses it, when it is first needed:

| Tool | Needed when | How a source installation installs it |
| --- | --- | --- |
| ngspice | a circuit runs or an analysis is computed | **Windows:** ngspice's own DLL package from ngspice's releases on SourceForge. **macOS, Linux:** built from ngspice's sources (needs a C compiler and make; a few minutes) |
| the AVR emulator (simavr) | a circuit with a microcontroller runs | built on the computer from simavr's sources; needs a C compiler and the headers of avr-libc |
| KiCad's symbol libraries | the catalog is first read (in every installation) | KiCad's archive of a pinned version |

Every download is checked against a pinned SHA-256. A banner in the circuit says what is being
installed and, when a tool could not be installed, what to install
([Troubleshooting](Troubleshooting#a-circuits-tool-could-not-be-installed)).

What the AVR emulator needs to be built (source installation only):

| System | Install |
| --- | --- |
| macOS | `xcode-select --install`, `brew tap osx-cross/avr` and `brew install avr-gcc` |
| Linux | `sudo apt install build-essential avr-libc` |
| Windows | MSYS2 (UCRT64) with `mingw-w64-ucrt-x86_64-gcc` and `mingw-w64-ucrt-x86_64-avr-libc` |

ngspice can also come from the system: Homebrew (`brew install libngspice`), the package manager
(`sudo apt install libngspice0`; S-parameters need ngspice 44 or newer) or a KiCad installation.
KiCad's symbols of an installed KiCad are used as they are.

Where a tool is looked for, the first place that has it wins:

1. the path in *Settings → Circuits* (*libngspice*),
2. `openscilab/vendor/<platform>/` - the applications bring ngspice and the AVR emulator there; in a
   checkout, `python tools/build_vendor.py` builds them there,
3. `vendor/<platform>/` in the settings directory - where openSciLab installs what is missing (always
   there in the applications, e.g. KiCad's symbols),
4. the system: Homebrew, the package manager, a KiCad installation.

*Settings → Circuits* has:

* *KiCad's symbol libraries are part of the catalog* and folders of your own KiCad symbols,
* *Model libraries*: folders of SPICE model libraries for every circuit,
* *Install the tools automatically when they are missing* (on by default),
* *libngspice*: a library file of ngspice of your own (*Choose...*),
* *Tools*: where each tool was found, or *missing*,
* *Install the missing tools now*.

## See also

* [docs/circuits.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/circuits.md) - the
  reference: every component, own components, the file, Python.
* [Flows](Flows) and [Data view](Data-view) - measuring a circuit through its probes.
* [Devices](Devices) - the devices whose pins a circuit can use.
