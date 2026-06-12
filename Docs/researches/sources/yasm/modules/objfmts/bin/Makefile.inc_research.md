# Research: sources/yasm/modules/objfmts/bin/Makefile.inc

## Purpose
This Automake include adds the flat binary object-format source, registers binary-related modules, and includes binary object-format tests.

## Important APIs/Data Structures
It appends `modules/objfmts/bin/bin-objfmt.c` to `libyasm_a_SOURCES`, appends `objfmt_bin objfmt_dosexe` to `YASM_MODULES`, distributes `tests/Makefile.inc`, and includes the tests fragment.

## Control Flow
The parent object-format makefile includes this fragment; compilation, module registration, and nested test registration then become part of the build.

## Dependencies
It depends on the parent Automake variables and the binary implementation exporting both `yasm_bin_LTX_objfmt` and `yasm_dosexe_LTX_objfmt`.

## Integration Points
This file connects the binary object-format implementation and its test suite to Automake builds.

## Risks
CMake registration names only `objfmt_bin`, but this Automake fragment registers both `objfmt_bin` and `objfmt_dosexe`, so cross-build-system parity should be watched.

## Test/Build Signals
Automake builds should compile `bin-objfmt.c`, register both modules, and include `modules/objfmts/bin/tests/bin_test.sh` in `make check`.
