# Research: sources/yasm/modules/dbgfmts/codeview/CMakeLists.txt

## Purpose
This CMake fragment registers the CodeView debug-format module with the Yasm build.

## Important APIs/Data Structures
- `YASM_ADD_MODULE(dbgfmt_cv8 ...)` declares the `dbgfmt_cv8` module.
- Registered sources are `dbgfmts/codeview/cv-dbgfmt.c`, `dbgfmts/codeview/cv-symline.c`, and `dbgfmts/codeview/cv-type.c`.
- No runtime data structures are defined in this build fragment.

## Control Flow
When included by `modules/dbgfmts/CMakeLists.txt`, the fragment invokes the parent-provided `YASM_ADD_MODULE` macro, which is expected to append the module and sources to the build graph.

## Dependencies
It depends on the CMake macro `YASM_ADD_MODULE` being defined by the surrounding Yasm build system and on the three listed CodeView source files being present.

## Integration Points
This is the CMake registration point for `yasm_cv8_LTX_dbgfmt` implemented in `cv-dbgfmt.c`. It also brings in symbol/line generation from `cv-symline.c` and type generation from `cv-type.c`.

## Risks
- The header `cv-dbgfmt.h` is not listed in this CMake fragment, so IDE/source grouping may depend on broader build logic.
- Omitting `cv-type.c` or `cv-symline.c` would leave `cv-dbgfmt.c` with unresolved generator calls.
- Module name drift would prevent users from selecting the expected `cv8` debug format.

## Test/Build Signals
CMake configuration should show `dbgfmt_cv8` as an added module. A complete build should compile the three CodeView sources and link the module registration symbol.
