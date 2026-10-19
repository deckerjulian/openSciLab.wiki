# Troubleshooting

This page collects the usual problems - a device that does not show up, missing permissions,
firmware that is too old, a trigger that never fires, streams that stop early, decoders, flows of
an earlier version, the tools of Circuits, the typeface - and says where the logs are and how to
report a problem.

openSciLab 0.1 is a beta, and the firmware has been tried on only a few boards so far.
If something fails on a board but works with the matching simulator, please
[report it](#reporting-a-problem).

## The application does not start

* **Windows** stops it with SmartScreen, **macOS** refuses an app that is not signed, **Linux**
  lacks FUSE for the AppImage or a library of Qt (*could not load the Qt platform plugin "xcb"*):
  see [Installation → First start](Installation#first-start).
* **macOS, running from source:** *Could not find the Qt platform plugin "cocoa"*. iCloud Drive
  marked the files of the virtual environment as hidden. openSciLab copies the Qt plugins to
  `~/Library/Caches/openSciLab/qt-plugins` by itself; if even that fails it says so and suggests
  `chflags -R nohidden` on the plugin folder. The lasting fix is a virtual environment iCloud
  ignores (`python -m venv .venv.nosync && ln -s .venv.nosync .venv`).
* **Settings or window look wrong:** *View → Layout → Reset layout* puts the window back, a right
  click on a tool bar → *Reset toolbar* the bar, *Defaults* in the settings every setting. A
  settings file that cannot be read is kept as `<name>.bad` next to the new one. To try a start
  with fresh settings without losing the old ones, set `OPENSCILAB_SETTINGS_DIR` to an empty
  folder.

## The typeface looks different (no Inter Tight)

openSciLab writes everything in **Inter Tight**. The typeface is not part of the application: the
first start downloads it from Google Fonts into the folder `fonts` of the settings directory and
waits for it a few seconds at most. Without a connection at the first start - or behind a proxy or
firewall that blocks the download - the system's font is used instead; nothing else is
affected. Every start tries again while files are missing, and a download that took longer than
the wait counts from the next start. So: start openSciLab once with a connection, then start it
again.

A file that does not match its pinned SHA-256 is not used. To provide the files yourself, put
Google Fonts' static files of Inter Tight (`InterTight-Regular.ttf`, `-Medium`, `-SemiBold`,
`-Bold`, `-Italic`) and `OFL.txt` into that folder, or point `OPENSCILAB_FONTS_DIR` to a folder
that has them.

## A device does not appear in the device list

The device list (*Devices* in the sidebar, part *Available*) shows only devices openSciLab can use:

* Pico boards with the openSciLab Pico firmware (USB ID `1209:3020`), as *openSciLab Pico on* and
  the port,
* Arduino boards, recognised by their USB identifiers, as *Arduino on* and the port,
* DSLogic analyzers, Rigol oscilloscopes with the bridge app, connected remote devices,
* entries to add a device by hand (*Network device...*, *Multiple devices...*, *Rigol oscilloscope by
  address...*) and the simulators.

Other serial ports are left out on purpose. Check, in this order:

1. **Wait or press *Refresh*.** The list looks for devices every 2 seconds (*Settings → Devices →
   Look for devices every*).
2. **The cable.** Many USB cables only charge; try one that carries data.
3. **Linux permissions.** Without the group `dialout` (`uucp` on Arch) the ports cannot be opened:
   `sudo usermod -aG dialout "$USER"`, then log in again. Right after plugging in, ModemManager may
   probe a new `/dev/ttyACM*` port for a few seconds.
4. **The firmware.** A Pico in bootloader mode or with other firmware (e.g. MicroPython) is not
   listed; a notice below the list says so and offers *Install firmware...*. A board with an older
   analyzer firmware is listed, but asks for an update when connected (see below). *Devices →
   Connected hardware* lists every board and device on the computer with its firmware; its *State*
   column says *up to date*, *update available*, *no openSciLab firmware* or *board not
   recognised*. See [Firmware](Firmware).
5. **Devices in the network.** A Pico W is added with *Network device...* (address and port), a
   Rigol without the bridge app with *Rigol oscilloscope by address...*. Remote devices only connect
   when *Settings → Remote devices → Accept remote devices* is on, with the same port and token on
   both sides. A firewall must let the connection through; macOS 15 asks once whether openSciLab
   may find devices on the local network.
6. **DSLogic:** it needs a udev rule on Linux and the WinUSB driver on Windows, and DSView must not
   use it at the same time; see [DSLogic](DSLogic).

When connecting fails, the reason is shown in red below the device list (*… could not be
connected: …*). A device that was unplugged or stopped answering is marked on its card (*… does
not answer. Check the connection, then Reconnect.*); press *Reconnect*.

## Firmware too old (or missing)

Every version of openSciLab works only with the firmware it comes with (the Pico firmware speaks
protocol 8, the Arduino firmware protocol 2 - an Arduino with the firmware of 0.1.0b2 or earlier
needs the update). A board with older firmware - also that of PiPiLogicAnalyzer or of the original
LogicAnalyzer - is recognised, but only to offer the update: connecting it shows *Firmware update
needed*. *Update firmware...* opens *Connected hardware*; press *Update firmware* in the board's row.
Capture settings and profiles are kept. All boards of a [multi device set](Multi-device-sets) need
the same firmware.

If the update itself fails:

* *There is no firmware image for this board*: the application found no images. The builds
  contain them; from source, unpack `openSciLab-firmware-pico-uf2.zip` into `firmware/uf2/` (see
  [Installation](Installation#running-from-source)).
* The bootloader cannot tell a Pico from a Pico W (or a Pico 2 from a Pico 2 W), so openSciLab asks
  *Which board is it?*. An image for the wrong chip (RP2040 or RP2350) is refused.
* The board does not reappear: on Linux the bootloader drive (`RPI-RP2`, `RP2350`) has to be
  mounted below `/media`, `/run/media` or `/mnt`. As a last resort hold BOOTSEL while plugging the
  board in and copy the `.uf2` file onto the drive by hand
  ([Firmware](Firmware#installing-by-hand)).
* The firmware of Arduino boards is installed with avrdude, bossac or esptool. *… is not
  installed* means the tool was not found: install it, or put it into the folder `tools` of the
  settings directory.

**An Arduino Mega 2560** restarts when its port is opened, and its bootloader runs before the
firmware answers; openSciLab waits until the bootloader is over, so connecting a Mega takes two to
three seconds. Its firmware is installed with the image for its chip (`openSciLab_megaatmega2560.hex`).

## The trigger never fires

While the data view waits, its state says *Armed, waiting for the trigger*; *Stop* (`Shift+F5`)
ends the wait. Then:

* **Is the signal there at all?** Capture once with the trigger *None: start capturing at once* and
  look at the channel. Check GND between board and circuit.
* **Edge:** the right channel, and *Falling edge* ticked or not.
* **Pattern:** a pattern compares **levels**, not edges, and fires as soon as the channels match;
  if they match already when the capture starts, it fires at once. The pattern starts at *First
  channel* and runs over consecutive channels of one trigger group (on a Pico channels 1-21 or
  22-24); the dialog names the usable channels.
* **External trigger:** on a Pico the trigger input is GP1, a 3.3 V input - 5 V signals need a
  level shifter or a divider.
* **Multi device set:** the board of the trigger channel evaluates the trigger and has to capture
  at least one channel itself.
* **Sequences:** a stage with a time limit that runs out starts the sequence over.
* **Streams** of a Pico have no trigger of their own; *Evaluate the trigger in the application*
  looks for the trigger in the stream instead (see [Data view](Data-view#software-trigger)).
* **Flows and the command line:** a capture in a flow waits until it triggers or the flow is
  stopped (`openscilab run --timeout` gives up after a number of seconds);
  `openscilab-cli capture --timeout` stops a capture that did not trigger.
* **Simulators:** check the *Signals* tab - with *Nothing connected* every channel stays low.

## A stream stops early (overflow)

A stream sends the samples over USB while capturing. When the device produces more than the
connection or the computer takes, it ends early with a message such as *The USB connection could
not keep up with the stream, so it stopped early. Lower the rate or capture fewer channels.* The
samples received until then are kept.

* **Stay within the limits.** A Pico streams 800 kB/s: 800 kHz with 8 channels, 400 kHz with 16,
  200 kHz with 24 - over USB only, not over WiFi and not as a multi device set. An Arduino Uno
  streams far less (about 11.5 kB/s). For short, fast captures use the buffer mode (*Buffer (device
  memory)* under *Acquisition*) instead.
* **Let openSciLab read the device undisturbed.** *Settings → Devices → Read devices on USB in a
  process of their own* (on by default) keeps drawing, flows and scripts from delaying the reading.
  *Read devices with a higher priority* also helps on a busy computer (macOS and Linux ask for the
  administrator's password).
* **The computer:** avoid hubs shared with cameras or disks, close programs that load the CPU, and
  record long streams to a fast disk.
* To see how a flow copes with an overflow, use a simulator: *Devices → Simulate faults*, the
  simulator, *Overflow the next stream*.

## Protocol decoders

**A decoder is missing.** *Help → Decoder search paths...* shows how many decoders were loaded and
from which folders. Own decoders are ordinary sigrok decoders - a folder with `__init__.py` and
`pd.py` - in the folder `decoders` of the settings directory (or a folder given with `--decoders`
or `OPENSCILAB_DECODERS`). Give yours an id of its own: for the same id the shipped decoder is
found first. Decoders are loaded once; restart openSciLab after changing one. A decoder whose
Python files cannot be imported is left out of the list: *Help → Decoder search paths...* names
it with the error (the log has it too); try it in sigrok-cli or PulseView.

**A decoder shows nothing or nonsense.**

* Open its settings (*Decoder settings* in the *Decoders* tab) and check the channels and options
  (baud rate, bit order, clock polarity …).
* Capture at least four times faster than the fastest signal of the bus.
* The first frame is often cut off by the start of the capture; look at the following ones, or use
  a trigger.
* With *Decode automatically* switched off, press *Decode now*.

Decoders are Python code that is executed: only add decoders you trust. More in
[Protocol decoders](Protocol-decoders); for the C64 bus see [C64 bus](C64-bus).

## A flow of an earlier version does not open

The node types were renamed after one scheme (`gen.tx_uart` is `generator.uart`, `gpio.write` is
`gpio.output`, `decode.*` is `decoder.*`, `dsp.*` is `signal.*`, `device.instrument` is
`device.device` ...), without compatibility: a flow saved before reports an *unknown node type*. A
script in the repository converts flows, panels (their bindings), Python and Markdown files in
place:

```bash
python tools/rename_nodes.py <folder>
```

It needs a clone of the repository (see [Installation](Installation#running-from-source)); keep a
copy of the folder first. The full list of the renamed nodes is in the
[changelog](https://github.com/deckerjulian/openSciLab/blob/main/CHANGELOG.md).

## A Circuits tool could not be installed

[Circuits](Circuits) needs ngspice (every circuit), the AVR emulator (circuits with a
microcontroller) and KiCad's symbol libraries (the catalog). openSciLab does not bring them: it
installs them from their own projects when they are first needed, and the banner in the circuit
shows the progress. When that fails, the banner says *... could not be installed:* with the reason
and what to install, and offers *Try again*. If *Install the tools automatically when they are
missing* is off, the banner says the tool *was not found* and offers *Settings...*.

What each system needs:

| Tool | Windows | macOS | Linux |
| --- | --- | --- | --- |
| ngspice | a connection (ngspice's DLL package from SourceForge, unpacked with Windows' own `tar`) | a C compiler and make (`xcode-select --install`), or `brew install libngspice` | a C compiler and make (`sudo apt install build-essential`), or `sudo apt install libngspice0` |
| the AVR emulator | MSYS2 with `mingw-w64-x86_64-gcc` and `mingw-w64-x86_64-avr-libc` | `xcode-select --install` and `brew install avr-gcc` | `sudo apt install build-essential avr-libc` |
| KiCad's symbols | a connection, or an installed KiCad | as Windows | as Windows |

* **The AVR emulator is always built on the computer**, from simavr's sources: a C compiler (`cc`,
  `gcc` or `clang` on the `PATH`, or `CC`) and the headers of avr-libc are needed. The headers of
  PlatformIO's AVR toolchain are found too; others are given with `AVR_LIBC_INCLUDE`.
* **Building ngspice** takes a few minutes; ngspice of Homebrew, the package manager or a KiCad
  installation is found by itself and needs no build. S-parameters need ngspice 44 or newer - a
  distribution's `libngspice0` can be older.
* *... could not be downloaded (no connection ...)*: the computer has no connection, or a proxy
  blocks it. *... did not match its checksum: it was not used*: the download was changed or cut
  off; try again.
* *... is in use: close openSciLab and install the tools again* (Windows): a loaded library cannot
  be replaced; restart openSciLab, then install.
* **Your own ngspice:** *Settings → Circuits → libngspice* takes the path of a library file
  (`ngspice.dll`, `libngspice.dylib`, `libngspice.so`) - *Choose...* picks it.
* *Settings → Circuits* lists under *Tools* where each tool was found (or *missing*);
  *Install the missing tools now* installs them at once and shows what went wrong.
* **KiCad's symbols:** with *KiCad's symbol libraries are part of the catalog* off, they are not
  downloaded; folders of KiCad symbols of your own are added under *KiCad symbols*. The catalog
  says when its index failed.

From a clone of the repository, `python tools/build_vendor.py` builds ngspice and the AVR emulator
and prints every step, which shows what a build lacks.

## A circuit does not run, or runs slowly

The banner above the schematic says why a circuit does not run:

* *The circuit cannot be simulated: ...* - with the problems; the schematic marks them too: pins
  that are not connected are red, a component whose pins are all on one net is said to be shorted,
  a component that cannot be simulated has a dashed frame.
* *There is nothing to simulate* - place components and wire them.
* When ngspice gives up during a run (a time step too small, a singular matrix) or its process ends,
  the run stops and the banner says so. *Circuit → View → Netlist* shows what ngspice was given.
* A microcontroller runs the firmware file (`.hex` or `.elf`) chosen in its inspector under
  *Firmware*; a malformed file is reported.

**Slower than real time:** a circuit runs live only while ngspice can compute its steps fast
enough; switching circuits need many. Set the circuit's *Tolerance* to 0.01, take a larger *Time
step*, switch *Current* off in the tool bar, or lower the *Speed*. An undamped LC needs an RC
snubber, as in a real circuit. More in [Circuits](Circuits#settings-of-the-circuit).

**Pins of connected devices** are exchanged 50 times a second - for signals of a few hertz. A
device that is not connected, a pin that cannot do it or is in use, or a device that stops
answering is shown at the component; the circuit runs on.

## Where the logs are

| What | Where |
| --- | --- |
| Problems of flows, the steps of a running flow, the application log | *View → Console* (`Ctrl+J`), tabs *Problems* (a double-click shows the node), *Execution* and *Log* |
| Everything about a device | its device document, tab *Overview* → *Copy the details* |
| The communication with the devices | start with `--debug-driver`: `driver_debug.log` in the settings directory |
| An error nobody caught (the status bar said *An error occurred*) | `crash.log` in the settings directory, with the traceback; *Help → Open the log folder* opens it |
| A crash of the application itself (it vanished) | `faults.log` in the settings directory: the stacks at the moment it died, also of a device process |
| A device process that stopped answering | the device is shown as disconnected after 10 s without a sign of life, or when a call took longer than 60 s; the application log says so. Connect it again |
| Command line errors | one line on stderr; `OPENSCILAB_TRACEBACK=1` shows the traceback |

To start a build with `--debug-driver`: `openSciLab.exe --debug-driver` in the folder on Windows,
`/Applications/openSciLab.app/Contents/MacOS/openSciLab --debug-driver` on macOS, the AppImage with
`--debug-driver` on Linux. Devices on USB are read in a device process of their own, which passes
on warnings and errors only; for the full log of a Pico, Arduino or DSLogic, switch off *Settings
→ Devices → Read devices on USB in a process of their own* and connect the device again while you
record.

The settings directory is `%APPDATA%\openSciLab` (Windows), `~/Library/Application
Support/openSciLab` (macOS) or `~/.config/openSciLab` (Linux).

## Reporting a problem

Open an [issue](https://github.com/deckerjulian/openSciLab/issues) with

* the version (*Help → About openSciLab*) and the operating system,
* the device and its details (*Copy the details* on the *Overview* tab),
* what you did, what you expected and what happened,
* if possible a capture file (`.lac`) or a flow that shows it, and the log.

Security problems do not belong in an issue; see
[SECURITY.md](https://github.com/deckerjulian/openSciLab/blob/main/SECURITY.md).
