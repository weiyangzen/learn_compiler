# Research: sources/yasm/modules/preprocs/raw/Makefile.inc

## Purpose
Registers the raw preprocessor implementation and its tests with the make-based build.

## Important APIs/Data Structures
Adds `modules/preprocs/raw/raw-preproc.c` to `libyasm_a_SOURCES`, appends `preproc_raw` to `YASM_MODULES`, distributes the test make fragment, and includes it.

## Control Flow
The parent makefile includes this fragment, compiling the raw module and adding test definitions from `raw/tests/Makefile.inc`.

## Dependencies
Depends on parent make variables and the test fragment path.

## Integration Points
Links raw preprocessing into the static Yasm module list and automated tests.

## Risks
Build-system drift between this file and `CMakeLists.txt` can cause one build mode to miss the module. Missing `EXTRA_DIST` entries can break distribution tests.

## Test/Build Signals
`make check` should include `rawpp_test.sh`, and normal builds should compile `raw-preproc.c`.
