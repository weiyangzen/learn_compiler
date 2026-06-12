# Research: sources/yasm/modules/listfmts/nasm/CMakeLists.txt

## Purpose
This CMake fragment registers the NASM-style listing-format module.

## Important APIs/Data Structures
It calls `YASM_ADD_MODULE(listfmt_nasm ...)` with `listfmts/nasm/nasm-listfmt.c`.

## Control Flow
CMake expands the module declaration into compilation and module-registration rules.

## Dependencies
It depends on `YASM_ADD_MODULE` and on the NASM list-format implementation source.

## Integration Points
The file connects `nasm-listfmt.c` to CMake builds as module `listfmt_nasm`.

## Risks
Name/source mismatches can produce a compiled source that is not discoverable as a listing module.

## Test/Build Signals
CMake builds should compile `listfmts/nasm/nasm-listfmt.c` and expose the `nasm` list format.
