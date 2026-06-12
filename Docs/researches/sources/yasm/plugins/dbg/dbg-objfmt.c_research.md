# Research: sources/yasm/plugins/dbg/dbg-objfmt.c

## Purpose
Debug object-format module that traces object-format callbacks and prints assembled object and symbol-table state.

## Important APIs/Data Structures
Defines `yasm_objfmt_dbg`, exported `yasm_dbg_LTX_objfmt`, and callbacks for create, output, destroy, default section, section switch, and special-symbol lookup.

## Control Flow
Control flow is organized around C functions `dbg_objfmt_create`, `dbg_objfmt_output`, `dbg_objfmt_destroy`, `dbg_objfmt_add_default_section`, `dbg_objfmt_section_switch`, `dbg_objfmt_get_special_sym`. The file initializes local state, validates input or module state, calls libyasm or libc helpers, and returns status or generated output according to its role.

## Dependencies
Depends on the C compiler, libc, local headers shown in the include list, and any libyasm APIs referenced by the implementation.

## Integration Points
Integrates either as a build-time utility or as a Yasm module/plugin component compiled by the adjacent CMake or Automake rules.

## Risks
Main risks are fixed-size buffers, ownership of allocated data, old C portability assumptions, and API contract drift with libyasm or generated-source consumers.

## Test/Build Signals
Build success, successful execution of the relevant tool or module registration path, and downstream generated-output comparisons are the useful signals.
