# Writing drivers

openSciLab never asks which kind of device is connected: a driver describes what its device can do
(its capabilities and facets - capture, GPIO, monitor, analog inputs and outputs, generator), and
the device list, the document of the device, the data view, flows, the command line and the
Python API offer what that allows. A plugin can also add node types and whole sections of the
window with documents of their own. This page says where to start; the reference is
[docs/drivers.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/drivers.md).

## Two ways to add a device

| | Plugin | Built in |
| --- | --- | --- |
| Where | a `.py` file or package outside openSciLab | `openscilab/driver/<device>/`, `openscilab/ui/devices/<device>.py` and `openscilab/plugins/<device>.py` |
| Changes to openSciLab | none | a driver, a device backend and a plugin that registers both |
| For | your own instruments, lab equipment, experiments | devices the project ships |
| Example | [`examples/plugins/counter_device.py`](https://github.com/deckerjulian/openSciLab/blob/main/examples/plugins/counter_device.py) | the Pico, Arduino, DSLogic and Rigol drivers |

A plugin is loaded from the `plugins` folder of the settings directory
(`~/Library/Application Support/openSciLab/plugins` on macOS, `%APPDATA%\openSciLab\plugins` on
Windows, `~/.config/openSciLab/plugins` on Linux), from a folder in the environment variable
`OPENSCILAB_PLUGINS`, or from an installed package with an entry point in the group
`openscilab.plugins`. It registers its kind of address (`mydevice:...`); from then on the device
opens like a built-in one - also in a device process of its own. The built-in devices are plugins
as well: those in `openscilab/plugins/` register their kinds the same way and load first;
*Help → Plugins…* and `openscilab-cli plugins` list them as *built in*.

A plugin can also add **node types** for the flows, with `@node` as the own nodes of a project
(see [Nodes](Nodes)); every flow and project knows them, the palette shows them in a group of
their own. Example:
[`examples/plugins/calibration_nodes.py`](https://github.com/deckerjulian/openSciLab/blob/main/examples/plugins/calibration_nodes.py).

## Sections and documents of a plugin

A plugin can add an area of its own to the window: an entry of the activity bar with a section of
the sidebar (beside *Project* and *Devices*), kinds of documents – files with their endings that
*File → New*, *File → Open file...*, the Project section and the session know – and icons.
*Help → Plugins…* lists what each plugin added. [Circuits](Circuits) is built this way
(`openscilab/plugins/circuits.py`); a small, complete example is
[`examples/plugins/notes_section.py`](https://github.com/deckerjulian/openSciLab/blob/main/examples/plugins/notes_section.py),
a section *Notes* with text notes of the project (`*.note.txt`).

A plugin registers them in a function `setup_ui()`, which only the application calls (the command
line and device processes never import Qt for a plugin):

```python
def setup_ui():
    from openscilab.ui.icons import register_icon
    from openscilab.ui.sections import register_document_type, register_section

    register_icon("note", "<path d='M5 3h10l4 4v14H5z'/><path d='M8 12h8M8 16h6'/>")
    register_section("notes", "Notes", "note", NotesSection, shortcut="Ctrl+Shift+M",
                     on_show=lambda widget: widget.refresh())
    register_document_type("note", "Note", (".note.txt",), open_note, new_note, icon="note",
                           folder="notes", description="A text note of the project")
```

* `register_section` (`openscilab/ui/sections.py`) – a key, a title, an icon and a factory that
  builds the section's widget for a window; optionally a shortcut and `on_show`, called whenever
  the section is shown.
* `register_document_type` – the kind of document, its title (*File → New*, open filters,
  messages), the endings of its files, a function that opens a file and one that makes a new
  document; optionally its icon, a folder every project has for its files (listed in the Project
  section) and the tool tip of *File → New*.
* `register_icon` (`openscilab/ui/icons.py`) – an icon of the plugin's own, as SVG paths.

The factory and the functions get a `ShellServices` (`openscilab/ui/shell/services.py`): what a
section or document may ask of the window – open a file, add and activate documents, the active
project and document, notify, show a section, the settings or the data, the device hub. A document
is a `DocumentWidget` (`openscilab/ui/documents/base.py`): the window shows its tool bar, menus,
inspector, undo and run state as for its own documents, and *Run* in the header runs it when it
runs something. A section that cannot be built is reported like a plugin that failed; the window
opens without it. The details are in
[docs/drivers.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/drivers.md#sections-and-documents-of-a-plugin).

## What a driver provides

* a subclass of `AnalyzerDriverBase` (`openscilab/driver/base.py`, free of Qt): channels, rates,
  limits, capabilities and the capture (buffer, stream);
* optional **facets** for what else the device does: GPIO, monitor, analog inputs, analog outputs,
  a generator, protocol transmitters - each unlocks the matching tabs of the device's document
  and flow nodes;
* a **simulator first**: new behaviour is written and tested against a simulated device or a fake
  transport, before hardware is involved
  ([Simulators](Simulators), [docs/simulator.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/simulator.md)).

The capability words and the protocols of the openSciLab firmware are specified in
[docs/protocols.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/protocols.md). A
device that is a computer of its own (a Raspberry Pi, the PC of a DAQ) needs no driver at all: it
talks to openSciLab over the network with the `openscilab_device` package, see
[Remote devices](Remote-devices).

## Protocol decoders

Decoders are not drivers: they are sigrok decoders in Python and are added by copying their folder,
see [Protocol decoders](Protocol-decoders).
