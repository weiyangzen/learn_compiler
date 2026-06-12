# Research: sources/yasm/modules/objfmts/bin/CMakeLists.txt

## Purpose
This CMake fragment registers the flat binary object-format module.

## Important APIs/Data Structures
It calls `YASM_ADD_MODULE(objfmt_bin ...)` with `objfmts/bin/bin-objfmt.c`.

## Control Flow
CMake expands the module declaration into build rules for compiling the binary object-format implementation.

## Dependencies
It depends on `YASM_ADD_MODULE` and on the source file exporting the expected module symbols.

## Integration Points
The fragment is included from `modules/objfmts/CMakeLists.txt` and makes the `bin` object format available in CMake builds.

## Risks
`bin-objfmt.c` also defines a `dosexe` module, while this CMake file registers only `objfmt_bin`; module-generation logic must account for both exported modules if needed.

## Test/Build Signals
CMake builds should compile `objfmts/bin/bin-objfmt.c` and expose flat binary output support.
