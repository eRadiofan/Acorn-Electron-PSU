# Acorn Electron PSU Schematic

This project documents the circuit of the Acorn Electron internal power supply.

![Schematic](./Kicad/SVG/Acorn-Electron_PSU-PCB.svg)

Points of note:

- This is basically a buck converter on the +5V side, using the transformer primary as an inductor.
- -5V is produced by flyback during the Q5 off phase, coupled via the transformer's secondary winding

Photos of the PCB can be found in the [Images](Images) folder.
The full KiCad project is included in this repository.

There is also a KiCad circuit simulation (using ngspice) of the main part of the circuit.
