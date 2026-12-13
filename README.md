<h1 align="center">Ltspice - SPICE Circuit Simulator and Waveform Viewer on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Ltspice - analog circuit simulation, schematic capture, SPICE simulator, waveform viewer</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ltspice on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup Assistant</h2>

<p align="center">
  <a href="https://tarasovkavya.github.io/ltspice/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Ltspice

Ltspice is Analog Devices' free SPICE simulator for Windows, combining schematic capture, transient and AC analysis, and a waveform viewer in one desktop application for analog circuit design and verification.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | DirectX 10 capable | DirectX 11 capable |
| Storage | 500 MB free | 2 GB free for libraries and plots |
| Schematic format | .asc files | .asc with relative library paths |

## Recipes

### Recipe 1: Run a transient analysis on a new schematic

Simulate a circuit over time and inspect node voltages.

1. Open File > New Schematic and place components from the Component toolbar.
2. Wire the circuit and press R to rename nets you want to probe.
3. Choose Simulate > Edit Simulation Cmd, pick the Transient tab, and set Stop Time.
4. Click OK, place the simulation directive on the canvas, and press Run.

**Gotcha:** The .tran directive must sit on the schematic, not in a SPICE netlist window, or the run button ignores it.
​
### Recipe 2: Add a third-party model to a component

Attach a vendor .model or .lib file to a symbol you placed.

1. Place a generic symbol such as npn or a voltage source from the Component library.
2. Right-click the symbol and set Value to the model name.
3. Add a .lib or .include SPICE directive pointing to the model file with an absolute or relative path.
4. Press Run and check the error log for unresolved model names.

**Gotcha:** Model files copied into the install directory are overwritten on update; keep them in your project folder instead.

### Recipe 3: Measure rise time and overshoot on a waveform
​
Extract numeric timing values from a plotted trace.

1. Run a transient simulation so a waveform appears in the plot pane.
2. Right-click the plot and choose View > Visible Traces to confirm the signal is plotted.
3. Use the cursor tools to place two markers on the rising edge.
4. Read the delta time and peak value from the cursor readout box.

**Gotcha:** Cursor readouts snap to stored time points, so increase the maximum timestep in .tran for finer resolution.

### Recipe 4: Sweep a parameter across several runs

Compare circuit behavior for multiple component values.

1. Replace a fixed value with a parameter, for example {RVAL}, in the component's Value field.
2. Add a .step param RVAL list 1k 2k 5k directive on the schematic.
3. Run the simulation and open the plot pane.
4. Cycle traces with the up and down arrow keys to inspect each step.

**Gotcha:** Nested .step directives multiply run counts, so a 3x3 sweep runs nine simulations and can slow large circuits.

### Recipe 5: Export waveform data to a text file

Move simulation results into a spreadsheet or script.

1. Run the simulation and make sure the trace you want is visible in the plot pane.
2. Choose File > Export Data as Text in the waveform window.
3. Select the traces and the time range to export.
4. Save the .txt file and open it in a spreadsheet or parser.

**Gotcha:** Exporting the full time base of a long transient produces large files; restrict the range first.

### Recipe 6: Save a reusable subcircuit block

Turn a working circuit section into a hierarchical block.

1. Draw the subcircuit on its own schematic and label every input and output net.
2. Add a .subckt directive naming the block and its pins.
3. Save the file as a .asc or .cir and place a hierarchical sheet symbol in the parent schematic.
4. Wire the sheet pins and run the parent simulation to verify connectivity.

**Gotcha:** Net labels inside the subcircuit are local; only pins on the .subckt line connect to the parent sheet.

## FAQ

### How do I change the default font size in the waveform viewer?

Open Tools > Control Panel, go to the Waveforms tab, and adjust the font settings there. The change applies to new plot windows, so reopen existing plots to see it.

### Can Ltspice import a SPICE netlist from another simulator?

Yes. Open the .cir or .net file directly, or paste the netlist into a new schematic text block. Unsupported vendor-specific directives appear in the error log and must be edited manually.

### Where are user-created symbols and libraries stored?

By default they live under the documents folder in the Ltspice installation tree. Use Tools > Control Panel to check or change the symbol and library search paths.

### Why does my simulation stop with a "singular matrix" error?

A singular matrix usually means a floating node, a missing ground reference, or a zero-ohm loop. Add a ground symbol, check for unconnected pins, and insert a small series resistance where loops exist.
​
## Notes

Ltspice is a trademark of Analog Devices, Inc. Windows is a trademark of Microsoft Corporation. Screen layouts, dialog names, and file behavior can differ between releases; consult the vendor documentation for the version you run.

<!-- m:8a4fee270e -->

