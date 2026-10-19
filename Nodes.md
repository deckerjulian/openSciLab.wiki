# Nodes

An overview of the node families of a [flow](Flows): what each family is for and one or two typical
uses. The complete list with every node is in
[docs/lab.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/lab.md#nodes); in the
application the palette shows a node's description as a tooltip, and the inspector shows it above
the parameters.

## Finding your way

The node palette beside the flow groups the nodes by family, in this order: where values come
from, what works on them, where they go. A node's type is `group.noun` - what the node *is* -, so
its type names its family: `measure.frequency` is in *Measurements*. On the canvas a node shows
its group by the colour of its title bar and by its icon.

| Palette group | Types | For |
| --- | --- | --- |
| Devices | `device.*` | the device itself, capturing, streaming, reading pins periodically |
| GPIO | `gpio.*` | setting and reading pins, pulses, PWM, analog outputs |
| Generators | `generator.*` | waveforms, patterns, replaying captures, sending UART/SPI/I²C |
| Decoders | `decoder.*` | the 133 sigrok protocol decoders |
| Measurements | `measure.*` | frequency, period, duty cycle, counts, min/max/mean/RMS, setup/hold |
| Signal processing | `signal.*` | thresholds, filters, FFT, derivative, integral, averaging, formulas |
| Conversions | `convert.*` | one type of value into another |
| Control | `control.*` | timers, sweeps, sequences, state machines, comparisons, ranges, Python code |
| Time | `time.*` | sync signals, aligning devices, measuring latency |
| Remote devices | `remote.*` | devices on another computer (values, outputs, commands, clock) |
| Data | `data.*` | writing and reading files, long-term logging, tables, buffers, bundles |
| Views | `view.*` | scope, chart, XY chart, spectrum, number, LED, table, log |
| Report | `report.*` | sections, tables, charts and checks of a report |
| Structure | `structure.*` | comments and groups on the canvas |

The node types were renamed after this scheme after 0.1.0b2, without a compatibility layer: a
flow, panel, Python script or Markdown file written with the old names (`gen.tx_uart`,
`dsp.filter`, `decode.uart`, `timing.sync`, ...) is converted with
`python tools/rename_nodes.py <folder>` in a checkout of the repository;
[tools/rename_nodes.py](https://github.com/deckerjulian/openSciLab/blob/main/tools/rename_nodes.py)
also holds the table of every old and new name (`gen.tx_uart` → `generator.uart`, `gpio.write` →
`gpio.output`, `control.counter` → `measure.count`, ...).

Many nodes that need a device have a `device` input: wire it to the `device` output of a device
node. Parameters take quantities with units (`1 kHz`, `20 ms`, `3.3 V`). Ports follow one scheme
too: `in` / `out` for the main flow of values, `trigger` acts once per value, `start` / `stop`
for what keeps running, `arm` arms a capture, `reset`, `done` when it is over; an `Event` input
takes any value. A check (`control.compare`, `control.range`, `report.check`) sends `result`
(whether it holds) and the events `passed` and `failed`.

## Devices

`device.device` is the device (its `address`: `sim:uno`, `pico:COM5`, `circuit:<file>`, ...; for
a simulator `signals` says what it simulates). `device.capture` captures once with channels, rate, length and
trigger, or again on every value at `arm`; with a `clock` channel it samples on the edges of that
clock (state mode). `device.stream` sends blocks of samples while it runs. `device.monitor` reads
pins and analog inputs a few times a second.

* *Capture on a trigger*: `device.capture` with `trigger: {edge: rising, source: D8}`, wired to a
  scope and a measurement (*Examples → Basics → Edge trigger*).
* *Watch something slow*: `device.monitor` on an analog input into a chart
  (*Examples → Digital I/O → Monitor*).

## GPIO

`gpio.output`, `gpio.input`, `gpio.pulse` (pulses timed by the device), `gpio.pwm` (its
`frequency` and `duty`) and `gpio.analog_output` (the voltage of an analog output, at `value`).

* *Blink*: a `control.timer` ticks, a counter and `signal.math` turn the ticks into 1, 0, 1, ... for
  `gpio.output` (*Examples → Digital I/O → Blink*).
* *Stimulus*: the capture reports `armed`, a `control.sequence` waits 1 ms and triggers
  `gpio.pulse`, so the capture sees the pulses (*Examples → Digital I/O → Pulse train*).

## Generators

`generator.waveform` (sine, square, triangle, ramp, pulse, DC, noise), `generator.arbitrary` (a
formula, a CSV file or a signal), `generator.pattern` (digital patterns in SDL, built from blocks
with *Edit pattern…* in the inspector, see [Flows](Flows#the-inspector-and-the-node-editor-window)),
`generator.replay` (play a capture), `generator.file` (a saved `*.wave.yaml`), `generator.uart`,
`generator.spi`, `generator.i2c`. Their `sync` output marks each start, e.g. to arm a capture.

* *Function generator*: `generator.waveform` on an oscilloscope's generator, captured on CH1
  (*Examples → Generators → Function generator*).
* *Talk to a device*: `generator.i2c` reads a sensor with the board's own I²C
  (*Examples → Protocols → I²C sensor*).
* *Patterns on a real board*: one `generator.pattern` drives a clock, a data line and UART frames
  that a capture takes back (*Examples → Digital I/O → Loopback test (Pico W)*).

## Decoders

Every sigrok protocol decoder is a node (`decoder.uart`, `decoder.i2c`, `decoder.spi`, `decoder.can`,
...): a capture at `in`; the annotations as `events`, a `table` and `text` at the outputs. The
inspector assigns the decoder's channels from the channels of the capture wired to it. A decoder
that works on another one's output (`eeprom24xx` on `i2c`) is wired behind it.

* *Check a message*: `decoder.uart` → `text` → `control.compare` (*Examples → Protocols → Check a
  message*).

More in [Protocol decoders](Protocol-decoders).

## Measurements

`measure.frequency`, `period`, `duty`, `pulse_width`, `setup_hold` for digital signals;
`measure.min`, `max`, `mean`, `rms`, `peak_to_peak` for analog ones (each block of a stream gives a
value). `measure.count` counts the edges of a signal, the events of an event stream, the rows of
a table or the values that arrived (`total` adds up over the flow, a value at `reset` starts again;
it was `control.counter`).

* *Is the clock right?* `measure.frequency` on `capture.D8` → `report.check` with limits
  (*Examples → Measurements → Frequency and duty cycle*).
* *Scope measurements*: mean, RMS and peak to peak of four oscilloscope channels
  (*Examples → Analog → Scope measurements*).

## Signal processing

`signal.threshold` (analog to digital, with hysteresis), `signal.debounce`, `signal.filter` (low-pass,
high-pass, band-pass, band-stop: FIR or IIR), `signal.fft`, `signal.derivative`, `signal.integral`,
`signal.average`, `signal.resample` and `signal.math` (an expression of the inputs `a` to `d` with numpy,
e.g. `sqrt(a**2 + b**2)`).

* *Clean a noisy signal*: `signal.filter` before a measurement (*Examples → Analog → Low pass filter*).
* *A bouncing button*: count edges before and after `signal.debounce` (*Examples → Digital I/O →
  Button*).

## Control

`control.timer` ticks, `control.sweep` steps a value, `control.sequence` runs steps without code,
`control.state_machine` runs states with their outputs and ways out, `control.compare` (its
`operator`: `==`, `<`, `within`, `contains`, ...) and `control.range` (a value against `low` and
`high`; it was `control.limit`) decide, `control.python` runs code of your own. The inspector edits
the steps of a sequence and the states of a state machine as tables.

* *Characteristic curve*: `control.sweep` steps the duty cycle of `gpio.pwm`, `gpio.input` reads the
  voltage after each step, `data.table` and `view.xy` collect and draw the curve
  (*Examples → Control → PWM sweep*).
* *Traffic light*: `control.state_machine` drives three pins (*Examples → Control → Traffic light*).

## Data

`data.write` writes what arrives (captures as `.lac`, `.sr`, `.csv`, `.vcd` by the extension;
tables and other values as CSV; `numbered` for one file per value), `data.read` reads a capture
or table, `data.logger` records for hours to CSV or a capture on disk, `data.table` collects values
into rows, `data.buffer` keeps the latest values. `data.bundle` puts several values on one wire,
`data.unbundle` takes them apart again (its inspector offers the fields of the bundle wired in).

* *Log readings*: values into `data.logger` with a `.csv` path (*Examples → Data and reports → CSV
  logger*).
* *Work on a recording*: `data.read` instead of a device (*Examples → Basics → Read a capture
  file*).
* *Two values together*: frequency and duty cycle bundled into one CSV line (*Examples → Data and
  reports → Bundle*).

## Views

`view.scope` (captures in a data view, with decoders and cursors), `view.chart`, `view.xy`,
`view.spectrum`, `view.number`, `view.led`, `view.table`, `view.log`. While the flow runs they are
tiles of one document, *Views · flow* (the scope a data view in it). `view.chart` draws values over
time like a chart recorder; more traces are picked from the outputs of the flow (▾ beside
`inputs`). For a panel with the same displays use a [panel](Panels-and-reports).

* *Frequency over time*: a stream, a measurement, `view.chart` (*Examples → Basics → Stream*).

## Report

`report.section`, `report.table`, `report.chart` (diagrams), `report.check` (a minimum, a maximum
or an expected value ± tolerance) and `report.write` (HTML or PDF). See
[Panels and reports](Panels-and-reports).

## Conversions

`convert.channel` (one channel of a capture), `convert.events`, `convert.bit`,
`convert.analog`, `convert.number`. You rarely add them by hand: a wire whose types do not fit
offers the right conversion ([Flows](Flows#wires)).

## Structure

`structure.comment` and `structure.group` are notes and frames on the canvas (their size is set at
their frame, not in the inspector). A **subflow** is a part of a flow used like one node (type
`subflow.<name>`).

## Time

`time.sync` drives a sync signal on a pin, `time.align` puts a device on a reference's time by
that signal (the edges it matched at `matched`), `time.latency` measures how late a device's
samples arrive. See
[Time and synchronization](Time-and-synchronization).

## Remote devices

`remote.input` (values of a device on another computer, with the time they were measured),
`remote.output` (an output, applied at a given time), `remote.command` (a command) and
`remote.align` (align its clock with a sync signal). They run in real time only. See [Remote devices](Remote-devices).

## Nodes of your own

**Inside a flow:** `control.python` holds code. `async def run(ctx)` runs with the flow
(`ctx.emit(port, value)`, `await ctx.sleep(seconds)`, `await ctx.receive(port)`,
`ctx.device(name)`, `ctx.log(text)`); `def on_input(ctx, port, value)` is called for every value
on an input. Its parameters `inputs` and `outputs` name the ports. The editor highlights the code
and completes `ctx.`, `np.` and the port names; the inspector picks the inputs from the outputs
of the flow (▾) (*Examples → Python → Python node*).

**For a project:** every function with `@node` in a `.py` file in the project's `nodes/` folder is a
node type in the palette:

```python
from openscilab.lab import In, Out, Param, node


@node("example.double", inputs=[In("value", "Scalar", optional=False)], outputs=[Out("out", "Scalar")])
def double(value):
    return value.value * 2


@node("example.blink", outputs=[Out("level", "Bool")], params=[Param("period", "quantity", "1 s", "s")])
async def blink(ctx):
    for _ in range(3):
        ctx.emit("level", True)
        await ctx.sleep(ctx.quantity("period") / 2)
        ctx.emit("level", False)
        await ctx.sleep(ctx.quantity("period") / 2)
```

A plain function is called with the latest values of its inputs whenever one changes; its result
goes to the output (a dict of values for several outputs, `None` for nothing). An `async def`
taking `ctx` runs with the flow. For periodic work use `await ctx.sleep_until(start + n * period)`,
which keeps the period; `await ctx.device_call(...)` calls a device without holding up the other
nodes. The example is *Examples → Python → Own nodes*.

**For every flow and project:** a plugin brings node types with the same `@node` - a `.py` file in
the `plugins` folder of the settings directory, or an installed package (see
[Writing drivers](Writing-drivers)). Its nodes appear in the palette in a group of their own
(`node_group("calib", "Calibration")` names it), in every project, in flow files and on the
command line; *Help → Plugins…* lists them. A flow that uses a node of a plugin that is not
installed says so. A complete example with a two-point calibration and an NTC thermistor is
[`examples/plugins/calibration_nodes.py`](https://github.com/deckerjulian/openSciLab/blob/main/examples/plugins/calibration_nodes.py);
the details are in
[docs/drivers.md](https://github.com/deckerjulian/openSciLab/blob/main/docs/drivers.md#nodes-of-a-plugin).
