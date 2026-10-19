# Getting started

This page shows around the window and the start page, walks through a first measurement with a
simulator (no hardware needed) and with a real board, and explains projects and the settings.

Shortcuts are written with `Ctrl`; on macOS that is `Cmd`.

## The window

| Part | Where | What it holds |
| --- | --- | --- |
| Header | top | the openSciLab mark, *Search commands...* (`Ctrl+K`), *New* (a flow; its arrow offers the rest of *File → New*), *Open*, *Save*, *Examples*, then *Run*, *Pause* and *Stop* for the active document and *Real time \| Virtual time* beside them |
| Activity bar | far left | the sidebar sections *Project* (`Ctrl+Shift+E`), *Devices* (`Ctrl+Shift+D`), [*Circuits*](Circuits) (`Ctrl+Shift+C`) and the sections of plugins; at the bottom *Start* (the start page) and *Settings* |
| Sidebar | left | *Project*: open documents, the files of the project, its data, recent files. *Devices*: *Connected* devices with what each does now, *Available* ones (a click connects one) and the *Simulators*, with *Boards and firmware* below. *Circuits*: the circuits of the project and the catalog of components |
| Documents | middle | data views, flows, panels, waveforms, circuits, devices, *Boards and firmware*, the views of a running flow, in tabs with their close button inside the tab |
| Node palette | beside a flow | the nodes to drag into the flow (*View → Node palette*, `Ctrl+Shift+N`) |
| Inspector | right | the properties of what is selected: a node, a panel widget, a component, the flow - or the analysis of a data view (`Ctrl+Alt+I`) |
| Console | bottom | *Problems*, *Execution* (what a flow does), *Log* and a *Python* console (`Ctrl+J`) |
| Status bar | bottom | notes, the problems (a click opens them), *Real time* or *Virtual time*, the connected devices (a click shows them), unsaved documents |

**The sidebar starts folded away** the first time: a click on an entry of the activity bar (or
`Ctrl+B`) opens it at its width; after that it is as it was left. Clicking the icon of the section
that is shown hides the sidebar again. The sidebar, the inspector and the node palette open at their
widths of the theme (wider with a larger text size), at most a share of the window - about a fifth
each for the sidebar and the inspector, so the document keeps about half on a small screen - and
never narrower than their contents need. A click on an entry opens it in every list of the sidebar
(with `Ctrl` or `Shift` held a click selects, e.g. two captures to compare). A right click on the
activity bar (or *View → Customize the activity bar...*) shows, hides and orders its entries and
can put names under the icons. The parts of a sidebar section open and close with a click on their
header. Tool bars give way when the window is narrow (the rest moves into a `⋯` menu); a right
click on a bar offers *Customize toolbar...*, and *View → Customize the header...* arranges the
header.

A document tab has a menu on its right click: *Close*, *Close others*, *Split right*, *Split down*,
*Open in a new window*; dragging a tab off its bar opens it in a window of its own as well.
*View → Layout → Save layout as...* keeps an arrangement, *Reset layout* restores the default one.

**Menus:** *File* (*New*, open, recent, save, *Save project as...*, *Save project as template...*,
close, *Settings...*), *Edit* (undo, redo, *Command palette...*), the menus of the active document
(*Flow* for a flow; *Data*, *Analyze* and *Display* for a data view; *Circuit* for a circuit),
*View* (sidebar, inspector, console, node palette, tabs, splits, layouts, *Start*), *Run* (*Run*
`F5`, *Pause* `F6`, *Step* `F10`, *Stop* `Shift+F5`, *Virtual time*, *Use simulators for every
device*), *Devices* (*Connect...*, *Show the device list*, *Open device*, *Data view of*,
*Disconnect*, *Boards and firmware*, *Simulated faults*), *Examples* and *Help*. *Help → Keyboard
shortcuts...* lists every shortcut and can be searched; *Help → Online documentation* opens this
wiki.

**One way to run:** *Run*, *Pause* and *Stop* in the header (and the *Run* menu with its keys) act
on whatever the active document runs - a flow or a panel (*Run*), a capture in a data view or with
a device (the button says *Capture*), a waveform (*Play*), a circuit (*Run*). No document has run
buttons of its own. While a run is paused, *Run* says *Resume*.

The **command palette** (`Ctrl+K`, the search field in the header, or *Edit → Command palette...*)
finds every command, open document, recent file and example by a few letters of its name.

openSciLab writes everything in one typeface, **Inter Tight** (SIL Open Font License). It comes with
openSciLab, with its license, so every platform shows the same letters.

## The start page

![The start page](https://raw.githubusercontent.com/wiki/deckerjulian/openSciLab/images/start-page.png)

On the first start openSciLab shows the start page, and nothing else; when documents were saved
in the last session, it opens them again (see [Settings](#settings)). The start page comes back
with *Start* at the bottom of the activity bar, *View → Start* or *Examples → All examples (start
page)*.

* **Try a simulator** opens a menu of the simulated devices (*Simulated 16 channel device*,
  *Simulated Arduino Uno*, *Simulated Arduino Mega 2560*, *Simulated Pico*, *Simulated USB DAQ*,
  *Simulated DHO924S*, …). The chosen one is connected and its document opens. See
  [Simulators](Simulators).
* **Connect a device** opens the dialog *Connect a device*: boards found on USB (*Detected*),
  entries for devices in the network (*Add by hand*) and the *Simulators*.
* **New flow**, **Open file...**, **Open project...**.
* Below them, every project of the example library is a **tile**, sorted by category, with a
  search field (*Search the examples*). A click opens the project as a temporary copy (see
  [Projects](#projects)); every one of them runs with simulators.
* On the right, the **recent** files and projects (behind *Recent* when the page is narrow).

**Your templates** comes first once you saved a project as a template of your own (see
[Projects](#projects)). The next category, **Start a project**, holds the plain starting points:

| Example | What it is |
| --- | --- |
| *Empty lab* | an empty flow with a simulated logic analyzer (`sim:free`), to build your own |
| *Logic Analyzer* | a data view that captures with the connected device; asks which one when several are connected, shows the device list when none is |
| *Data acquisition* | records the analog inputs of a measuring box until *Stop*, sets an analog output from a panel |
| *Synchronized instruments* | a logic analyzer and a measuring box on one time axis, aligned by a sync signal |
| *Remote measuring device* | a device on another computer, with the script to run there |

The other categories (*Basics*, *Digital I/O*, *Analog*, *Protocols*, *Measurements*,
*Generators*, *Control*, *Data and reports*, *Panels*, *Python*, *Advanced*, *Remote devices*,
*Time*, *Circuits*) are small examples that explain themselves; each one is a starting point too.
The *Examples* menu (and *Examples* in the header) has the same projects, one sub-menu per
category, and *All examples (start page)*. The full list is in
[examples/library/README.md](https://github.com/deckerjulian/openSciLab/blob/main/examples/library/README.md).

## A first measurement with a simulator

No hardware needed: the simulator *Simulated 16 channel device* (`sim:free`) has 16 channels with
simulated signals - an 8 bit counter on D0-D7 with its clock on D8, UART on D9, SPI on D10-D12, I²C on
D13-D14 and 1 kHz on D15.

### In the data view (the logic analyzer)

1. On the start page, choose **Try a simulator → Simulated 16 channel device**. Its document
   opens, with the tabs *Pins*, *Signals*, *Events*, *Timing* and *Overview*.
2. Press **Data view** in its header. A data view opens that captures with the simulator.
3. The tool bar of the data view shows the setup of the next capture: rate, length and the
   trigger button (here *No trigger*); *Capture setup...* opens all of it (channels, names,
   trigger, mode). The defaults - 100 MHz, 1 M samples (10 ms) - are fine.
4. Press **Capture** in the tool bar, or *Capture* in the header (`F5`). The state next to the
   setup says what happens (*Armed, waiting for the trigger*, *Receiving …*), then the waveform
   appears. The channels are numbered from 1, so D0 is *Channel 1* and D9 is *Channel 10*.
5. Decode the UART: the analysis of the data view is in the inspector on the right (*Decoders* in
   the tool bar, `Ctrl+1`). Tab **Decoders** → **Add decoder...** → search `UART` → **Add
   decoder**. The decoder is added at once; its channels and options open below the list. Choose
   *RX* = `10: Channel 10`; the baud rate is already 115200. **Apply**: the annotation rows of the
   decoder show the bytes of the text `openSciLab`.

![The data view](https://raw.githubusercontent.com/wiki/deckerjulian/openSciLab/images/data-view.png)

Zoom with the mouse wheel, fit the whole capture with `Ctrl+0`, and save it with `Ctrl+S`
(`.lac`, `.sr`, …). Everything the data view can do is on the page [Data view](Data-view), the
decoders on [Protocol decoders](Protocol-decoders).

To try something else, open the *Signals* tab of the device's document, choose for example
*UART* in *Simulates*, type your own text and press *Apply*; the next capture shows it.

### In a flow

1. *Examples → Basics → First capture* (or its tile on the start page). A flow opens: a device,
   a capture of five channels at 4 MHz, and a scope.
2. Press **Run** in the header (`F5`). The scope shows the capture in the document *Views · …* of the
   flow (a tile per view node); the nodes show their data.
3. Choose *Virtual time* beside *Run* (or *Run → Virtual time*) to run it as fast as possible and
   with the same result every time.

What flows are and how to build them: [Flows](Flows) and [Nodes](Nodes).

## A first measurement with a real board

The inputs of the boards tolerate **3.3 V** only. A 5 V signal needs a level shifter or a divider.

1. **Firmware.** A new Raspberry Pi Pico needs the openSciLab Pico firmware: hold its **BOOTSEL**
   button while plugging it in, open *Devices → Boards and firmware* (or *Boards and firmware*
   below the device list) and press *Install firmware* in its row. The application picks the right image,
   writes it and connects the board again. Details and other boards: [Firmware](Firmware).
2. **Connect.** The board appears in the sidebar under *Devices → Available* as *openSciLab Pico
   on* and its port. Click it (or use *Connect a device* on the start page). Its document opens.
3. **Wire.** Connect GND of the board to GND of your circuit and the signal to an input. On a Pico,
   channel 1 is GP2, channel 2 is GP3 and so on (GP2-GP22, then GP26-GP28); the *Pins* tab of its
   document shows the channel of every pin.
4. **Capture.** *Data view* in the header of its document opens the data view, as with the
   simulator. Set the rate (at least four times the fastest signal), the length and a trigger
   (*Capture setup...*), then *Capture* (`F5`).

Once a board is connected, the example *Logic Analyzer* opens a data view that captures with it
directly. Arduino boards, DSLogic analyzers, oscilloscopes and devices in the network are
described on [Devices](Devices).

## Projects

A project is a folder with everything of one measurement setup:

```
my-lab/
├── project.yaml     the project: name, devices, simulation wiring, files to open
├── flows/           flows (*.flow.yaml, Python flows)
├── panels/          panels (*.panel.yaml)
├── nodes/           own node types (Python)
├── waveforms/       waveforms (*.wave.yaml, *.sdl)
├── data/            what the flows write: captures, tables, logs, reports
├── tests/           flow tests against the simulator
└── circuits/        circuits (*.circuit.yaml), see Circuits
```

`project.yaml` names the devices every flow of the project can use, so a flow can be moved from a
simulator to the real device by changing one line:

```yaml
project: My lab
devices:
  la: sim:free          # later: pico:/dev/ttyACM0 or pico:COM5
open: [flows/main.flow.yaml]
```

* **New project:** open an example (start page, *Examples*, or *File → New → Project from an
  example...*). It opens as a **temporary project**, a copy in a temporary folder, so the library
  stays as it is.
* **Saving:** the first *Save* (`Ctrl+S`) of a document of a temporary project, or *File → Save
  project as...*, asks for a folder name and copies the whole project there (by default into
  `~/Documents/openSciLab`). Closing the last document of a temporary project that was not saved
  asks *Save project...* or *Discard*.
* **Opening:** *File → Open project...* (`Ctrl+Shift+O`) takes a folder with a `project.yaml`;
  *File → Open recent* lists recent projects and files.
* **Your own templates:** *File → Save project as template...* keeps the project of the active
  document as a template: a name, a description for its tile, and a copy of the project - its
  flows, panels, nodes, waveforms, circuits and devices, not the captures and results in its
  `data` folder; the documents open at that moment open again with it. Changed documents of the
  project are saved first. Your templates come first, as *Your templates*, on the start page and
  in the *Examples* menu; a new project from one is a temporary copy like any other. Delete one
  with a right click on its tile (*Delete template...*), or *Examples → Your templates → Delete*.
  They are kept in the folder `templates` of the settings directory (see [Files](Files)).
* The sidebar section *Project* lists the flows, panels, waveforms and circuits of the project
  and, under *Data*, the files in its `data/` folder; a click opens one, a right click on two
  selected captures offers *Compare the two captures*.

A flow that does not belong to a project writes its files next to the flow file, or into a
temporary folder while it is not saved.

## Settings

*File → Settings...* (`Ctrl+,`; on macOS *openSciLab → Settings...*, `Cmd+,`), or *Settings*
at the bottom of the activity bar.

| Page | Settings |
| --- | --- |
| Appearance | *Theme*: *Dark* (default), *Light* or *Like the system* - applies after a restart, which openSciLab offers (*Restart now*). *Text size*: 10 px by default; 12 px gives the roomier spacing of earlier versions. The waveform stays dark in both themes |
| Startup | *Show the start page*; *Open the saved documents of the last session again* (on by default; unsaved documents never come back); *Connect the devices of the last session again* (off by default) |
| Navigation | what the *Mouse wheel* does in the flow graph and the waveform: *Zooms* or *Moves* (with Ctrl/Cmd the other); *Turn the zoom direction around* |
| Data | the *Folder* for new projects and save dialogs without a project; how many *Recent entries* are kept |
| Devices | *Look for devices every* … seconds; *List the simulators with the devices*; *Read devices on USB in a process of their own* (on by default); *Run simulators of USB devices in a process of their own*; *Read devices with a higher priority* |
| Remote devices | accept devices on other computers, port and token; see [Remote devices](Remote-devices) |
| Time | what this computer's clock follows (NTP, PTP), measured latencies; see [Time and synchronization](Time-and-synchronization) |
| Circuits | KiCad's symbol libraries in the catalog, folders of symbol and model libraries, the tools (ngspice, the AVR emulator) and *Install the missing tools now*; see [Circuits](Circuits) |

*Defaults* resets every setting. The settings are stored in `preferences.json` in the settings
directory (see [Installation](Installation#where-openscilab-keeps-its-files)); the environment
variable `OPENSCILAB_THEME=light` or `dark` overrides the theme for one start.
