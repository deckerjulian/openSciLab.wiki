# Devices

This page covers the instruments openSciLab works with: which devices are supported and what each
can do, how to connect them over USB or the network, the device list, the document of a device
with its tabs, and the overview of the connected hardware.

## Supported devices

| Device | Connection | What openSciLab does with it | State |
| --- | --- | --- | --- |
| Raspberry Pi Pico, Pico 2, Pico W, Pico 2 W, RP2040-Zero, LogicAnalyzer Interceptor, LogicAnalyzer board V2 of gusmanb (inputs only, behind level shifters) | USB or WiFi, with the openSciLab Pico firmware | 24 channel logic analyzer (28 on the Interceptor) up to 100 MHz (200 MHz with the *Turbo* images), streams over USB, trigger sequences, state mode, 2 to 5 boards as one analyzer; GPIO, PWM, pulses, analog inputs, monitor, pattern generator, square wave, UART/SPI/I²C | version 8 tested on a Pico 2 on gusmanb's LogicAnalyzer board V2 (captures, streams, monitor, latency; inputs only on that board) and on a Pico W with loopback wires (captures, streams, state mode, trigger sequences, GPIO, PWM, pulses, monitor, pattern generator, UART/SPI/I²C) |
| Arduino Uno, Nano, Mega 2560, Uno R4 Minima, ESP32, ESP32-S3 | USB, with the openSciLab Arduino firmware | logic analyzer of its pins (buffer, stream, state), analog inputs, GPIO, PWM, monitor, pattern / square / arbitrary waveform generator (DAC on the R4 and the ESP32), UART/SPI/I²C; on the Mega 2560 all 70 pins | tested on a Mega 2560 (all 70 pins): inputs and outputs, analog inputs, monitor, buffer and stream captures, pattern generator; the other boards not yet |
| DreamSourceLab DSLogic Plus, U2Pro16, U3Pro16, U3Pro32 | USB, with the DSView firmware | logic analyzer up to 1 GHz, streams, stream to disk, adjustable threshold | experimental, tested on a U2Pro16 ([DSLogic](DSLogic)) |
| Rigol DHO900 series (DHO914, DHO914S, DHO924, DHO924S) | network: SCPI, or the openSciLab bridge app on the instrument; USB (USBTMC) | 4 analog channels, edge trigger on them or on the 16 logic channels, large captures arriving progressively, the built-in generator (S models), its screen live with its settings beside it, captures as set on the instrument | tested on a DHO924S (modified firmware NK v0.5.2): network, bridge app, USB; the logic channels D0–D15 too, together with the analog ones - they need a firmware that gives them out over SCPI (Rigol 00.01.05.00.00 or later by its release notes; the NK mod only with a patch of its library) |
| Measuring devices on other computers | network, with the Python package `openscilab_device` | values, sampled signals, outputs and commands with the time they happened | beta ([Remote devices](Remote-devices)) |
| Circuits (`circuit:<file>`) | built in; the applications bring ngspice and the AVR emulator (a source installation installs them into openSciLab's vendor folder when first needed) | the probes of a circuit simulated live as analog and logic channels; Arduino Uno, Nano, Mega 2560 and ATmega chips running a firmware file | new ([Circuits](Circuits)) |
| Simulators | built in | everything above, several at once, wired together | ready ([Simulators](Simulators)) |

The firmware of the Pico and Arduino boards belongs to openSciLab; how it gets onto a board is on
the page [Firmware](Firmware). New kinds of devices can be added as drivers or plugins, see
[Writing drivers](Writing-drivers).

openSciLab never asks which model a device is. Every device reports what it can do (its
*capabilities*), and its document, the capture setup and the nodes of a flow offer exactly
that. The *Overview* tab of its document lists what a device reported.

## The device list

The device list is the *Devices* section of the sidebar: click *Devices* in the activity bar on
the left, press `Ctrl+Shift+D`, or choose *Devices → Show the device list*. It has two parts that
open and close with a click on their header:

* **Connected** – the devices openSciLab has open, each in a few lines that follow what it does
  (every second while the list is shown):
  * a coloured dot for its state (connected, simulated, busy, error, disconnected), its name and
    what its capture does: *Ready*, *Armed*, *Receiving 45 %*, *Failed*, *Disconnected*;
  * how it is connected (`sim:pico · simulated`, `pico:/dev/ttyACM0`);
  * the settings of its next capture: rate, samples, channels, trigger, *stream* – those of the
    capture bar of its data view, else the ones it keeps; a device without captures lists what it
    offers (GPIO, monitor, generator, ...);
  * how long a capture lasts (*3.28 ms of signal*) and a bar with its **load**: how much of a
    running capture arrived (*received 45 %*), how much of the link a stream uses (*link 40 %*),
    what a device read in a process of its own takes of a processor core (*process 12 % CPU*) –
    from 90 % the bar turns orange: the stream may overflow –, else how much of the device memory
    a capture uses (*memory 25 %*; said only when it does not fill the memory, as the capture
    setup does by default).

  A click opens the document of the device. A right click offers *Open*, *Use in a flow* (a
  device node in the open flow, or a new one), *Data view*, *Disconnect* and *Disconnect all
  devices...*; the button in the header of the part disconnects all of them as well.
* **Available** – what can be connected. A click connects an entry. The button in the header
  (*Look for devices again*) looks for devices at once.

| Entry in *Available* | What it is |
| --- | --- |
| *Autodetect* | the Pico board that is plugged in; with several boards, `Autodetect (2 Picos)` asks whether to combine them ([Multi device sets](Multi-device-sets)) |
| `openSciLab Pico on /dev/ttyACM0, S/N …` | a Pico board with the openSciLab firmware on this serial port |
| `Arduino on COM4 (…)` | an Arduino board, also clones with a CH340, CP210x or FTDI chip (and the CH9102 of ESP32 boards) |
| `DSLogic U2Pro16 (USB 2, 1:4)` | a DSLogic analyzer with its model, USB speed and bus position |
| `Rigol DHO924S at 192.168.1.20` | an oscilloscope whose bridge app announces itself in the network |
| `… (USB, <serial number>)` | an oscilloscope on USB (USBTMC), with its name and serial number |
| `climate (remote, 192.168.1.30, ± 0.4 ms)` | a measuring device on another computer that has connected to openSciLab |
| *Network device...* | a Pico W or Pico 2 W over WiFi (asks for its address) |
| *Multiple devices...* | 2 to 5 Pico boards as one analyzer |
| *Rigol oscilloscope by address...* | an oscilloscope that does not announce itself |
| *Remote devices (off): settings...* | opens *Settings → Remote devices*; while remote devices are switched on it reads `Remote devices: port 24050...` |
| *Simulators* (with the number of entries) | the group of simulated devices; a click opens or closes it |

Below the list, *Boards and firmware* opens the [connected hardware](#connected-hardware). When a Pico is
plugged in that is in bootloader mode or runs other firmware (MicroPython, for example), a notice
appears with *Install firmware...*. If a device cannot be connected, the reason shows as a banner
in the device list instead of a dialog.

*Settings → Devices* sets how often the list looks for devices (unplugged ones are noticed then),
whether the simulators are listed, whether devices on USB are read in a process of their own (on
by default: nothing else the application does can make a stream overflow), whether that
process runs with a higher priority, and whether simulators of USB devices run in a process of
their own as well (on by default, see [Simulators](Simulators)).

## Connecting a device

**From the list.** Plug the board in; it appears under *Available* the next time the list looks
(or press *Look for devices again*). Click it. Opening runs in the background, so the window stays
usable while a board or a network address is slow to answer. The document of the device opens
when it is done.

**From the menu.** *Devices → Connect...* (`Ctrl+Shift+K`) or *Connect a device* on the start
page shows the dialog *Connect a device* with everything that can be connected, in three groups:
*Detected*, *Add by hand* and *Simulators*. Choose one and press *Connect*.

**Over USB on Linux** your user has to be in the `dialout` group (see
[Installation](Installation)); a DSLogic needs a udev rule (see [DSLogic](DSLogic)).

**A Pico W or Pico 2 W over WiFi.** Install the WiFi image of the firmware ([Firmware](Firmware)),
connect the board over USB once and press *Network settings...* on the *Overview* tab of its
document: *Access point*, *Password*, *Device address* and *Port*, then *Save to device*. After a
restart the board joins the network. Then connect it with *Network device...*: the dialog *Connect
to a device on the network* asks for *Address* and *Port*. Over WiFi a board captures into its buffer; streams
need USB.

**An Arduino board.** Opening its serial port restarts the board, which takes a few seconds. A
board that does not answer the first request is restarted once more (DTR) and asked again after
1.5 s of silence; a Mega 2560 known by its USB identifiers is asked only once its bootloader is
over (a request during its first second kept the bootloader from starting the firmware).

**A Rigol oscilloscope.** With the openSciLab bridge app running on the instrument it appears in
the list by itself. Otherwise use *Rigol oscilloscope by address...*: port 5560 is the bridge app,
port 5555 the instrument's own SCPI server (slower, no progressive transfer). Over USB it appears
in the list by itself as well (`rigol:usb`, or `rigol:usb:<serial number>` with several); on Linux
that needs the udev rule
[`packaging/linux/60-rigol.rules`](https://github.com/deckerjulian/openSciLab/blob/main/packaging/linux/60-rigol.rules).
Only the models the driver knows are opened (DHO914, DHO914S, DHO924, DHO924S; the generator only
on the S models). When the bridge app does not run on the instrument, its document offers to
install it; see [Firmware](Firmware#bridge-app-for-the-rigol-dho900).

**A device on another computer** connects to openSciLab, not the other way round: see
[Remote devices](Remote-devices).

**A board with old firmware** is not opened. openSciLab asks *Firmware update needed* and, with
*Update firmware...*, shows the board in the connected hardware with the update that fits it.

**A board whose firmware does not fit it** is not opened either: gusmanb's LogicAnalyzer board V2
with the image of a bare Pico 2, whose outputs would drive against the board's level shifters. A
warning offers *Install the firmware for this board*; *Use it at my own risk* takes a tick that
confirms the risk (kept for this board), and its document then says so in a banner. See
[Firmware](Firmware#boards).

**Next start.** *Settings → Startup → Connect the devices of the last session again* connects them
when openSciLab starts (off by default).

## The document of a device

![The document of a device](https://raw.githubusercontent.com/wiki/deckerjulian/openSciLab/images/device-card.png)

Every connected device has a document of its own, named after it. The header shows the name, the
state, what the device is (kind, address, firmware) and these buttons:

* *Data view* – opens the data view of the device, where its captures are set up and shown
  ([Data view](Data-view)). Only devices that capture have it. While the document of a device is
  the active one, *Run* in the header (F5) reads *Capture* and captures with its capture setup;
  the data view shows the capture.
* *Use in a flow* – puts the device into a flow: the open flow, or a new one.
* *Stream to disk* – a stream of the device to the disk until *Stop* that keeps everything (as
  long as the disk has room); the recording opens in the data view. Only devices that stream
  have it.
* *Web control* – the instrument's own web page in the browser (a Rigol oscilloscope).
* *Disconnect*, or *Reconnect* when the device was unplugged, disconnected or stopped answering.

Below the header a line names the settings of the next capture (rate, samples, channels, trigger).
Problems with the device – it was unplugged, a capture failed – appear as a banner here. Capture
profiles are loaded and saved in the data view (*Profiles* in its tool bar).

The document shows only the tabs the device has:

| Tab | Shown for | What it holds |
| --- | --- | --- |
| *Front panel* | an oscilloscope (Rigol DHO900) | its screen live, touched with the mouse as on the instrument, and its settings beside it (run, stop, single, time base, channels, trigger, acquisition); *Capture with this setup* captures as set on the oscilloscope, *Open in a window* shows the screen in a window of its own |
| *Remote* | remote devices | the latest value of every input, fields for the outputs, buttons for the commands, how well the device's clock is known |
| *Pins* | every device | the pins with their channel, name and abilities; with GPIO also mode, value and actions |
| *Signals* | simulators | what the simulator simulates, its wires and its emulated USB link ([Simulators](Simulators)) |
| *Events* | simulators | what the simulated device did, with its time |
| *Send* | devices that send UART, SPI or I²C with their own hardware | send frames and see what a target answers |
| *Cache* | a Rigol with the bridge app | the captures the app keeps, with *Refresh*, *Delete*, *Delete all* and *Set limit* |
| *Timing* | devices that capture | how the samples are placed in time and how well |
| *Overview* | every device | the device's functions with what each does, capture limits, capabilities, board, firmware, connection |

### Pins

For devices with GPIO a strip above the table shows the pins with their level; a click selects a
pin. The table has the columns *Pin*, *Channel* (numbered as in the data view: CH1, CH2, …),
*Name* (from the capture setup), *Can* (the pin's abilities and logic level) and, for devices with
GPIO, *Mode*, *Value* and *Action*. Reserved pins are greyed out with the reason, e.g. the trigger
pins of a [multi device set](Multi-device-sets).

* **Mode** of a pin: *Input*, *Input (pull-up)*, *Input (pull-down)*, *Output*, *PWM*, *Analog
  input* – as far as the pin can.
* **Actions**, only those of the pin's mode: a switch (*Off* / *On*), a pulse of a set width
  (*Pulse*), PWM with frequency and duty cycle (*PWM*), a voltage on an analog output (*Set*).
* The first time a pin drives, openSciLab asks (*Drive it*): a 5 V output can damage a 3.3 V input,
  and two outputs against each other short-circuit.
* **All outputs safe** turns every output back into an input; on this tab `Esc` does the same.
* **Monitor** reads the inputs periodically (readings per second next to it) and shows levels and
  voltages, analog ones with a short history – on a Pico also those of its analog inputs
  (GP26–GP28, A0–A2). **Record** records the monitor as a slow capture in a data view. A remote
  device has no *Monitor* box: it sends its values by itself.
* **Stimulus: capture with** a device, then **Arm and pulse**: arms a capture (on this or
  another device) and then pulses the selected pin once, so the capture sees the response.

Everything set on a device while one of its captures runs becomes a marker in that capture.

### Timing

The *Timing* tab shows how the samples of the device are placed on the time axis and how well,
and holds what makes it better:

* the *Sample clock*: *Own sample clock (offset and drift are fitted)* or *Shared or external
  sample clock (only the offset is fitted)*;
* the **latency**, measured with a loopback: choose the *Output* and the channel it is *wired to*,
  the *Rate* and the *Mode*, then *Measure* (a simulator is wired with *Wire them (simulator)*);
  measured latencies are kept until *Forget the latencies*;
* a **sync output** on a pin (*Pin*, *Seed*, *Start*);
* *This computer's clock...* (*Settings → Time*), and two buttons that open the matching examples.

All of it is explained in [Time and synchronization](Time-and-synchronization).

### Overview

* **Device** – buttons for what the device can be asked to do, as far as it can, each with what it
  does beside it: *Capture setup...*, *Self-test...*, *Test signals of the board...*, *Network
  settings...*, *Restart device...*, *Restart into the bootloader...*, *Update firmware...*,
  *Install bridge app...* (*Update bridge app...* when it runs; a Rigol), *Reconnect* and *Copy the
  details*. Self-test and test signals are described on the page [Firmware](Firmware#checking-a-board).
* **Capture limits** – how many samples a capture in the device's buffer can hold, by the number
  of channels (*Min. pre-trigger*, *Max. pre-trigger*, *Max. post-trigger*, *Max. total*).
* **Capabilities** – *Facets* (what the device offers: Capture, GPIO, Monitor, Analog inputs,
  Analog outputs, Generator, ...), *Reported* (the capabilities as the device sends them) and
  *Unlocks*.
* **Connection and details** – board, firmware version and build, chip, the connection (port,
  USB data or network address).

*Copy the details* puts everything on this tab on the clipboard – please add it to a bug report.

## Disconnecting

*Disconnect* in the document of the device, in the right-click menu of the device list or in
*Devices → Disconnect* closes a device, in the background. openSciLab asks first while a capture runs, outputs are driven or a running flow
uses the device.

*Devices → Disconnect all devices...* (also the button in the header of *Connected*) closes every
device after one question that names each device and what disconnecting it interrupts. Running
captures and recordings stop, outputs are released.

A device that was unplugged is marked *disconnected*, one that stopped answering is marked with an
error. Its document stays open and offers *Reconnect*.

## The Devices menu

| Entry | What it does |
| --- | --- |
| *Connect...* (`Ctrl+Shift+K`) | the dialog *Connect a device* |
| *Show the device list* | the *Devices* section of the sidebar |
| *Open device*, *Data view of*, *Disconnect* | each opens a list of the connected devices |
| *Disconnect all devices...* | see above |
| *Boards and firmware* | the [connected hardware](#connected-hardware), to install or update firmware |
| *Forget sets of several Picos...* | forget the remembered order of multi device sets |
| *Simulated faults* | disconnect, delay or restart a simulated device, overflow its next stream ([Simulators](Simulators)) |

## Connected hardware

*Devices → Boards and firmware* (or *Boards and firmware* below the device list) opens *Connected
hardware*, which lists every board and
device connected to this computer – open or not – with the firmware on it:

| Column | Content |
| --- | --- |
| *Device* | e.g. *openSciLab Pico*, *Board in bootloader mode (RP2040)*, *Raspberry Pi board*, a DSLogic |
| *Connection* | port, drive or address |
| *Firmware* | version and board, e.g. `firmware 8.0 · Raspberry Pi Pico · RP2040` |
| *State* | *up to date*, *update to 8.0*, *board not recognised*, *no openSciLab firmware* or *wrong firmware for this board* (gusmanb's LogicAnalyzer board V2 with the image of a bare Pico) |

Each row has its buttons: *Open* for an open device (its document) and for one that is not open
yet, and *Install firmware*, *Update firmware* or *Reinstall firmware* for Pico boards. *Choose an
image...* writes any `.uf2` file by hand, *Refresh* looks again. Simulated devices are not listed
here. The firmware of an Arduino is installed with PlatformIO or avrdude. The page
[Firmware](Firmware) describes installing step by step.

## From the command line

`openscilab-cli devices` lists the connected devices, `openscilab-cli info <address>` describes
one. Every device has an address, e.g. `pico:/dev/ttyACM0`, `pico-net:192.168.1.5:24000`,
`arduino:COM4`, `dslogic`, `rigol:192.168.1.20`, `rigol:usb` or `sim:uno`; flows use the same addresses. See
[Scripting](Scripting).
