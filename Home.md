This parser is meant to be used in RDT framework.

The goal is to extrude addresses variables and functions from object files with theirs addresses so that testing framework can communicate with testing agent embedded in device code to write/read/execute binary code in device memory.

For that, the parser extrudes from object file:
- custom types (structures, unions) and their attributes
- types and addresses of global variables
- types and addresses of functions

To achieve that code needs to be compiled with dwarf comments embedded in object file.
Each file used in compilation will result in separate generated file with python code containing all information listed above. 
