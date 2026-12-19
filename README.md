# 16chOut Module
## General information about the module.

This module is based on ISO1540, TCA6416A, ULN2803 chips.

* 16-channel open-collector digital output module.   
* Outputs based on ULN2803 ICs, which feature protection diodes for inductive loads (e.g., relay coils).
* Module controlled via the I2C bus (TCA6416 IC).
* I2C address configurable via solder jumpers.
* Arduino libraries available for the TCA6416 IC.
* Galvanic isolation from the microcontroller circuit.
* Isolation based on the TI ISO1540 IC.
* All outputs and power connections are located on a single edge, enabling vertical mounting on the target PCB (minimizing PCB footprint).
* I2C input pins are compatible with popular XH2.54 connectors.

## KiCad Lib
[KicadLibrary](https://github.com/krzychoooo/KicadLibrary)   
Kicad symbol:   
<picture><img src="img/16chOut_symbol.PNG" style="border: 4px solid grey"></picture>   
Example use:   
<picture><img src="img/16chOut_ExampleUse.PNG" style="border: 4px solid grey"></picture>   
Real foto:
<picture><img src="img/16chout.jpg" style="border: 4px solid grey"></picture>   
Schematic:
<picture><img src="img/16chout_sch.PNG" style="border: 4px solid grey"></picture>

