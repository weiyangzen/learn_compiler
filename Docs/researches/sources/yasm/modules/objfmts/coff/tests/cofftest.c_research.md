# Research: sources/yasm/modules/objfmts/coff/tests/cofftest.c

## Purpose
C companion program documenting runtime expectations for the COFF assembly fixture.

## Important APIs/Data Structures
Declares external functions `lrotate` and `greet`, external data `asmstr`, `selfptr`, `textptr`, `integer`, and `commvar`, then uses `printf` for validation output.

## Control Flow
Calls `lrotate` with two counts, prints the assembly string, initializes `integer` and `commvar`, calls `greet`, and compares C addresses with pointers emitted by assembly.

## Dependencies
Depends on the object produced from `cofftest.asm`, C standard I/O, and a linker environment compatible with the symbol naming convention.

## Integration Points
Not directly invoked by `coff_test.sh`; it documents and enables manual link/runtime testing of the generated COFF object.

## Risks
Because automated tests compare object bytes rather than run this C program, ABI or linker regressions may need manual reproduction.

## Test/Build Signals
Expected runtime text describes correct rotate results, string contents, integer values, and pointer equality.
