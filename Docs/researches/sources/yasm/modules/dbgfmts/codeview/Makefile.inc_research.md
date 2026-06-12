# Research: sources/yasm/modules/dbgfmts/codeview/Makefile.inc

## Purpose
This Automake fragment registers CodeView debug-format sources, module metadata, and distribution-only documentation for the Automake build.

## Important APIs/Data Structures
- `libyasm_a_SOURCES` receives `cv-dbgfmt.h`, `cv-dbgfmt.c`, `cv-symline.c`, and `cv-type.c`.
- `YASM_MODULES += dbgfmt_cv8` registers the module name.
- `EXTRA_DIST += modules/dbgfmts/codeview/cv8.txt` distributes CodeView notes or documentation.
- Test Makefile includes are present but commented out.

## Control Flow
When included from `modules/dbgfmts/Makefile.inc`, this fragment appends sources to the static library source list, registers the module identifier, and adds extra distribution content.

## Dependencies
It depends on Automake variables `libyasm_a_SOURCES`, `YASM_MODULES`, and `EXTRA_DIST`. Runtime compilation depends on the listed CodeView source and header files.

## Integration Points
This is the Automake counterpart to `codeview/CMakeLists.txt`. It ensures `cv-dbgfmt.c` provides the module entry, `cv-symline.c` provides symbol/line output, and `cv-type.c` provides type output.

## Risks
- CMake and Automake source lists must stay aligned.
- Commented-out tests indicate potential historical test coverage that is not active through this fragment.
- Missing `cv8.txt` would affect distribution packaging even if compilation succeeds.

## Test/Build Signals
Automake build success should include the CodeView sources in `libyasm.a` and register `dbgfmt_cv8` in the module list. Distribution checks should include `cv8.txt`.
