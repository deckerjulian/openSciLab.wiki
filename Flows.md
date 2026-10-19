# Flows

A flow is a measurement program drawn as a graph: nodes that capture, measure, decide, generate,
store and show, connected by wires. This page covers the flow editor, running and debugging a flow,
the values that travel on the wires, the `*.flow.yaml` file and, briefly, flows written in Python.

![The flow editor with the node palette, a flow and the inspector](https://raw.githubusercontent.com/wiki/deckerjulian/openSciLab/images/flow-editor.png)

## What a flow is

* **Nodes** do one thing each: capture with a device, measure a frequency, compare a value, write a
  file, show a chart. [Nodes](Nodes) gives an overview of all families.
* **Wires** carry values from an output (right side of a node) to an input (left side). A node runs
  when values arrive; timers, sweeps and sequences run by themselves.
* **Devices are nodes too.** A `device.device` node stands for a device (a simulator such as
  `sim:uno`, a board such as `pico:/dev/cu.usbmodem1`, a circuit such as
  `circuit:circuits/filter.circuit.yaml`, or a device already open in the device list). Its `device` output is wired to every node that uses it: capture, stream, monitor,
  GPIO, generator. Without an address the node is the project's device of the same name.
* A flow is saved as `*.flow.yaml`. The same flow can also be written as a Python script.

The quickest way to a working flow is an example: the projects in the *Examples* menu and on the
start page are flows with simulated devices that run without hardware, and each one is a starting
point for your own.

## Making a flow

* *New flow* on the start page, *New* in the header, or *File → New → Flow* (Ctrl+N).
* A flow that is not saved yet writes its files into a scratch folder; a saved flow writes next to
  its file; a flow of a project writes into the project's `data/` folder (listed in the sidebar).
* *Save* asks for a `*.flow.yaml` name. In a project the dialog starts in its `flows/` folder.

Shortcuts on this page say Ctrl; on macOS it is Cmd.

## The editor

The flow document has three views, switched in its tool bar: **Graph** (the canvas), **YAML** (the
file itself, editable) and **Python** (the same flow as a script, read only). Edits in any view
change the same flow, with undo and redo for every step (*Edit → Undo / Redo*).

### Adding nodes

* **Node palette**: beside a flow whose graph is shown (*View → Node palette*, Ctrl+Shift+N shows or
  hides it). Search with *Search nodes* - it finds nodes by title, group, keywords and description
  -, then drag a node onto the canvas or double-click it. Its first group, *Devices*, offers the
  open devices, the project's devices and every simulator as ready device nodes. The palette keeps
  which groups are open; the *Decoders* group starts closed and loads when you open or search it.
* **On the canvas**: press Tab, or just type a name; a search opens at the pointer and shows each
  node with its icon, title and group. New nodes do not land on top of each other.
* **Tool bar**: *Add node…*. A right click on the empty canvas offers *Add node…*, *Comment*, *Paste*
  and *Select all*.
* **Device list**: right-click a connected device, *Use in a flow* (also *Use in a flow* in the
  header of the device's document).

A node that needs a device is wired at once when the flow has exactly one device node; adding the
first device node wires the nodes that were waiting for one (the status bar says what was wired).

### Wires

* Drag from a port to another port. While you drag, the ports the wire fits light up and the wire
  snaps to them (or to the right port of the node you drop it on).
* Drop a wire on the empty canvas: a list of the nodes it fits opens; the chosen node is placed
  there and wired.
* A wire that does not fit says why above the graph. If a conversion exists, the message has a
  button that names the conversion node (*Insert Analog*, *Insert Events*, ...) and puts it in
  between (see the table below). A wire that is broken (a port that is gone, a type that no longer
  fits) is drawn dashed, with the reason in its tool tip.
* Right-click a wire: *Insert a node…* or *Remove wire*. Right-click a port: *Add a connected
  node…* or *Disconnect all*. Delete or Backspace removes the selected nodes and wires.
* Most inputs take one wire, and a new wire replaces the old one; inputs that collect (a log, a
  table, a counter, a scope) take several. A `device` wire fits only `device` inputs; an `Event`
  input (`trigger`, `arm`, `start`, `stop`, `reset`) takes any value. Wires are coloured by the
  type of value they carry.

| From | To | Conversion node |
| --- | --- | --- |
| Analog | Digital | `signal.threshold` (1 above a threshold, with hysteresis) |
| Digital | Analog | `convert.analog` (logic levels as volts) |
| Digital | Event | `convert.events` |
| Analog | Scalar | `measure.mean` |
| Digital | Scalar | `measure.duty` |
| Scalar | Bool | `control.compare` (at or above 0.5) |
| Bool | Scalar | `convert.number` |
| Event | Table | `data.table` |
| Event | Scalar | `measure.count` |
| States | Digital | `convert.bit` |
| Capture | Digital, Analog | `convert.channel` |

### What a node shows

A node shows its group by the colour of its title bar and by its icon, its title (and its name
where that says more), the settings of its summary with their values - defaults too, so a new
timer shows its interval - and its ports by name. The shape of a port tells its kind (round:
values and events, square: signals, diamond: captures and tables, hexagon: devices), its colour
the type. Required inputs without a wire are marked, and a badge on the node counts its problems.

### The inspector and the node editor window

Select a node and the **inspector** on the right shows its title, group and type, its
description and the problems found at it, then:

* **Settings** - a field per parameter (units in brackets, required ones marked with `*`). What is
  wrong with a value is said right under its field. Changes apply at once.
* **Advanced** - the settings most nodes leave as they are, folded away unless one of them is set.
* **Node** - its *Name*, a *Comment* and *Stop before this node (breakpoint)*.

**The inspector offers what the flow knows.** Where the values a parameter can take are known, it
offers them as a choice instead of free text: the pins of the wired device that can do what the
node needs, the channels of the capture wired to a decoder, a channel of the states wired into
`convert.bit`, the clocks of a device's state mode, the generator outputs of the generator's kind,
the initial state of a state machine, the pulled inputs of a Python node, the annotation rows of a
decoder, `…` to choose a file. A value that is not among them stays and is marked. A parameter
that does not count now is **locked**, with the reason in its tool tip: a wire sets it, or it
belongs to another setting (the tolerance of a check without an expected value, the value of a
comparison with `b` wired, the duration of a capture that has samples, the clock edge without a
clock, ...).

**Inputs chosen from the flow:** the traces of a chart, the inputs of a Python node, the columns
of a table and the fields of a bundle pick outputs of the flow from a list (▾): a tick adds an
input named after the output and wires it, unticking removes both. An unbundle offers the fields
of the bundle wired into it.

**Editors of their own:**

* the **trigger** of a capture: *none (at once)*, an *edge* (rising or falling) or a *pattern*
  (`0`, `1` or `x` per channel, e.g. `10x1`) of a captured channel;
* the **pattern** of `generator.pattern`: *Edit pattern…* builds the tracks from a block per pin -
  *Clock*, *Square wave*, *Constant*, *Counter bit*, *Bytes*, *UART text* or *SDL text* - with the
  pins of the device to choose from and a preview. *SDL text* shows and edits what the node
  stores; each block is kept as its SDL behind a comment that names it (`// clock period=2
  start=low`), so the pattern opens as blocks again, and SDL changed by hand stays text;
* the channels a **replay** maps to pins (the channels of the capture wired in, the pins of the
  device), **colours** (a colour dialog), **units** and `auto` values (a list to pick from; any
  other may be typed); the pins of SPI and I²C sending say their order;
* the steps of a **sequence** and the states of a **state machine** are tables (and YAML, a click
  away).

**Double-click a node** to open the same in a window of its own, with bigger text fields (Ctrl+Return
applies a big field). A double-click on the data a node shows opens that data in a view instead,
and a double-click on a subflow opens the subflow.

With nothing selected, the inspector shows the flow: *Name*, *Description*, *Seed* (random numbers
of simulators), *Duration* (empty: until the flow ends), the *Panels* that use the flow and *New
panel for this flow*.

Values that do not fit (a word where a number belongs, a pin the device does not have, a channel
the capture does not record) are problems at the node, under the field in the inspector and in the
*Problems* tab of the console. *Check* in the tool bar lists all problems.

### Arranging, groups, comments, subflows

* *Arrange* (Ctrl+Shift+L) lays the selected nodes, or all, out along their wires, as one undo step.
  *Auto-arrange* (shown as *Auto*) does it again whenever nodes or wires are added or removed.
* *Align left*, *Align top* and *Distribute* are in the *Flow* menu; a right click on the tool bar
  (*Customize toolbar…*) puts them into the bar.
* *Comment* adds a note; *Group* draws a frame around the selected nodes. A group carries the nodes
  inside it when it is moved; groups and comments resize at their lower right corner.
* *Make subflow...* (Flow menu, or the right-click menu with several nodes selected) asks for a
  name, moves the selected nodes into a subflow and puts one node in their place; the wires that
  crossed become its inputs and outputs. Double-click the subflow node (or *Open subflow*) to edit
  it in a tab of its own. Subflows are saved in the same file. Example: *Examples → Control →
  Subflow*.
* Cut, copy, paste, *Duplicate* (Ctrl+D) and *Select all* work with the wires between the nodes;
  the arrow keys move the selected nodes (with Shift farther).
* Every edit can be undone, and *Edit → Undo* names what it undoes (*Undo Add Timer*, *Undo Change
  interval of timer*).

### Moving around

Two fingers on a trackpad move the canvas, a pinch zooms. The mouse wheel zooms at the pointer
(Ctrl+wheel moves sideways, Shift+wheel up and down; *Settings → Navigation* can swap zooming and
moving). Space + drag or the middle button moves the canvas, `+` and `-` zoom. The *Flow* menu has
*Zoom in*, *Zoom out*, *Fit* (Ctrl+0) and *Actual size*. The overview (minimap) in the lower right
corner shows the whole flow, its nodes in the colours of their groups; click or drag in it to move
there.

## Running a flow

A flow has no run buttons of its own: *Run* in the header (F5) starts the active flow; *Pause*
(F6) and *Stop* (Shift+F5) are beside it, and the *Run* menu has them too, with *Step* (F10). The
console opens on its *Execution* tab.

| Setting | Meaning |
| --- | --- |
| *Real time* (beside *Run* in the header) | Timers wait real seconds, devices run as they do. Needed for real hardware and remote devices. |
| *Virtual time* (beside *Run*, or *Run → Virtual time*) | With simulators the flow runs as fast as possible, the clock jumps to the next thing that happens, and every run gives the same result. |
| *Run → Use simulators for every device* | Every device node of the flow uses a simulator instead of its address. |
| *Duration* (inspector of the flow) | End the flow after this time (real or virtual), e.g. `10 s`, `1 h`. |

The status bar shows whether the active flow runs in *Real time* or *Virtual time*. A flow ends when
nothing can happen any more, after its duration, or with *Stop*. Also after *Stop* or an error, what
it measured is written (the rows of a logger, recorded samples, the report). If a device is missing,
the message above the graph offers *Run with simulators*. If the flow cannot start, the message says
why and *Show problems* opens the list. Changes in the inspector while a flow runs apply to its next
run.

While the flow runs, every node shows its state, wires show the latest value (a small sparkline for
numbers), and nodes show their data below their parameters: a trace of the latest capture, the
latest value, the rows of a table. What the view nodes (scope, chart, number, ...) show is in one
document, *Views · flow* - a tile per view node, the scope in a data view - not a tab each.

### Looking at the data of a run

* **Run data** in the tool bar shows all data of the run in one [data view](Data-view) on one time
  axis: the channels of every capture, sampled signals, measurements as lines that step from value
  to value, checks as digital lines. It follows a running flow and the next run.
* *Show data* in a node's right-click menu (or a double-click on its data) opens the data of that
  node; a table opens as a table.
* *Show data in the nodes* and *Clear run data* are in the *Flow* menu.

### Debugging: pause, step, breakpoints

* *Pause* (F6) holds the flow; *Run* in the header turns into *Resume*.
* A **breakpoint** stops the flow before that node handles a value. Set it with the dot at the
  right of a node's title (it appears under the pointer), with *Breakpoint* in the node's
  right-click menu or with *Stop before this node (breakpoint)* in the inspector.
* While paused, *Step* (F10, *Run → Step*) lets one node handle one value. *Examples → Control →
  Timer and counter* is a good flow to try this on.

## Values and types

Every port has a type; a wire fits when both ends have the same type, or one of them is `Any`.

| Type | What it carries |
| --- | --- |
| `Digital` | a logic signal: samples of one channel with their rate and time |
| `Analog` | sampled voltages (or another unit) |
| `Scalar` | one number with its unit, e.g. a frequency |
| `Bool` | true or false, e.g. the result of a check |
| `Event` | something that happened at a time, possibly with data (a tick, a decoded byte) |
| `States` | samples taken on the edges of a clock (state mode) |
| `Capture` | a whole capture: several channels, digital and analog |
| `Table` | rows and columns |
| `Any` | whatever arrives |
| `Device` | the connection from a device node to the nodes that use it |

A capture or stream node also has an output per channel (`capture.D8`, `stream.AI0`), so a single
channel can be wired straight into a measurement. Blocks of a stream arrive one after another;
measurements work on each block. Parameters take quantities with units: `4 MHz`, `1.2 ms`, `3.3 V`,
`20 mA`, `50 %`. `5m` is 5 milliseconds; minutes are `5 min`.

Values wait at the inputs in the order they came; a node that is slow holds its senders back
instead of losing values. If nodes wait for each other for ever, the flow ends with the error
*deadlock*.

## The flow file

```yaml
flow: Counter
description: Captures the counter of the simulator and saves it.
settings:
  duration: 10 s
nodes:
  sim: {type: device.device, address: sim:free}
  cap: {type: device.capture, channels: [D0, D1, D8], rate: 4 MHz, samples: 20000,
        trigger: {edge: rising, source: D8}}
  scope: {type: view.scope, title: Counter}
  file: {type: data.write, path: counter.lac}
edges:
  - sim.device -> cap.device
  - cap.capture -> scope.in
  - cap.capture -> file.in
```

* Sections: `flow` (name), `description`, `settings` (`seed`, `duration`), `inputs` and `outputs`
  (of a subflow), `nodes`, `edges`, `subflows`.
* A node is its `type` and its parameters; `at: [x, y]` is its place on the canvas, `comment` its
  comment. An edge is `node.output -> node.input`.
* The file is read as YAML 1.2: only `true` and `false` are truth values (`on`, `off`, `yes` and
  `no` stay text, so a state machine may have a state `off`).
* The editor writes one tidy form, so files diff well; comments in hand-written files are not kept.
  Text of several lines (the code of a Python node, the SDL of a pattern) is written as a block
  (`|`), also inside a mapping, instead of a quoted line with `\n`.

In the **YAML view** the editor completes section names, node types after `type:`, parameters
that are not set yet, their values (choices, the pins and channels of the device) and the ports in
`edges`. The list opens by itself or with Ctrl+Space; Enter or Tab takes a completion. YAML with an
error stays as typed: leaving the view asks *Keep editing* or *Discard the changes*.

## Flows in Python

The same flow as a script, with the DSL of `openscilab.lab`:

```python
from openscilab.lab import flow, nodes as n

with flow("Counter") as f:
    sim = f.device("sim", "sim:free")
    cap = n.device.capture(sim, channels=["D0", "D1", "D8"], rate="4 MHz", samples=20000,
                           trigger=n.edge("D8"))
    cap.capture >> n.view.scope(title="Counter")
    cap.capture >> n.data.write(path="counter.lac")

result = f.run(fast=True)
```

`n.<group>.<name>(...)` adds a node, `a.out >> b.in` wires two ports. YAML and Python convert
into each other unchanged. The application opens such a script as a graph; *Save* then writes a
`.flow.yaml` and never overwrites the script. More in [Scripting](Scripting); an example is
*Examples → Python → Flow as a Python script*.

## See also

* [Nodes](Nodes) – what each family of nodes is for, and nodes of your own
* [Panels and reports](Panels-and-reports) – panels for a flow, reports with checks
* [Circuits](Circuits) – circuits whose probes a flow records (`circuit:` devices)
* [Time and synchronization](Time-and-synchronization) – when the samples of a flow were taken
* [Scripting](Scripting) – `openscilab run` and the Python API
* [docs/lab.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/lab.md) – the reference
  of flows, nodes, panels and projects
