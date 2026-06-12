# Research: sources/yasm/modules/dbgfmts/null/Makefile.inc

## Purpose
This Automake include adds the null debug-format implementation to the static library build and registers the module name.

## Important APIs/Data Structures
It appends `modules/dbgfmts/null/null-dbgfmt.c` to `libyasm_a_SOURCES` and appends `dbgfmt_null` to `YASM_MODULES`.

## Control Flow
The parent makefile includes this fragment, after which Automake compiles the C file into `libyasm.a` and includes the module in generated module-registration data.

## Dependencies
It depends on the parent build defining `libyasm_a_SOURCES` and `YASM_MODULES`, and on the implementation exporting the expected module symbol.

## Integration Points
This is the Automake-side integration for the no-debug-info format. Object formats that default to or allow `null` debug format rely on this module being present.

## Risks
Missing `YASM_MODULES` registration can compile the source but prevent runtime module selection. Missing `libyasm_a_SOURCES` can register an unavailable module.

## Test/Build Signals
A successful Automake build includes `null-dbgfmt.c` in `libyasm.a`, and module lists contain `dbgfmt_null`.
