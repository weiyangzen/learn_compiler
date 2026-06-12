# Research: sources/yasm/modules/dbgfmts/stabs/Makefile.inc

## Purpose
This Automake include adds the STABS debug-format implementation and its tests to the build and distribution.

## Important APIs/Data Structures
It appends `stabs-dbgfmt.c` to `libyasm_a_SOURCES`, appends `dbgfmt_stabs` to `YASM_MODULES`, distributes the tests makefile, and includes `modules/dbgfmts/stabs/tests/Makefile.inc`.

## Control Flow
When included by the parent makefile, it contributes compilation inputs and then expands the nested tests include so the STABS test script and fixtures are registered.

## Dependencies
It depends on Automake variables `libyasm_a_SOURCES`, `YASM_MODULES`, and `EXTRA_DIST`, plus the nested tests include path.

## Integration Points
This is the main Automake bridge from the STABS C implementation to the library and test harness.

## Risks
If the nested include is removed, the module may build without regression coverage. If the source is listed but the module is not added to `YASM_MODULES`, selection by `-g stabs` can fail.

## Test/Build Signals
Builds should compile `modules/dbgfmts/stabs/stabs-dbgfmt.c`; `make check` should include `modules/dbgfmts/stabs/tests/stabs_test.sh`.
