# Research: sources/yasm/libyasm/dbgfmt.h

## Purpose

`dbgfmt.h` defines the debug-format module interface for YASM. It lets debug-format implementations create per-object state, expose directives, generate debug information bytecodes, and clean up through a common module vtable.

## Important APIs and Data Structures

- `yasm_dbgfmt_base` is the required first field of any concrete debug-format object when not building Doxygen documentation; it stores the owning `yasm_dbgfmt_module`.
- `struct yasm_dbgfmt_module` contains `name`, `keyword`, optional `directives`, and function pointers for `create`, `destroy`, and `generate`.
- `yasm_dbgfmt_keyword()`, `yasm_dbgfmt_create()`, `yasm_dbgfmt_destroy()`, and `yasm_dbgfmt_generate()` are declared as public APIs and implemented as macros for normal builds.

## Control Flow

A selected debug-format module is passed to `yasm_dbgfmt_create()`, which calls the module's `create` function and may return NULL if the object format lacks required support. Later, `yasm_dbgfmt_generate()` retrieves the active debug-format object from `object->dbgfmt`, casts it through `yasm_dbgfmt_base`, and dispatches to the module's `generate` function with the object, line map, and error/warning collector. Destruction similarly dispatches through the embedded module pointer.

## Dependencies

This header relies on core forward declarations for `yasm_dbgfmt`, `yasm_dbgfmt_module`, `yasm_object`, `yasm_linemap`, `yasm_errwarns`, and `yasm_directive`, which are provided by the broader libyasm include stack. The generate macro assumes `yasm_object` has a `dbgfmt` member visible at the point of use.

## Integration Points

Debug-format modules register module descriptors with the module loader and expose directives to parser/directive handling. Object generation code uses this interface to add debug information after parsing and layout context is available. The module registry in `cmake-module.c` lists debug formats by reading `yasm_dbgfmt_module.name` and `.keyword`.

## Risks

Concrete debug-format structs must embed `yasm_dbgfmt_base` first; otherwise macro dispatch casts to the wrong address. The macro implementation evaluates arguments directly and provides little type safety. `yasm_dbgfmt_generate()` assumes `object->dbgfmt` is non-NULL and initialized. The create contract allows NULL, so callers must handle unsupported object/debug-format combinations.

## Test and Build Signals

Build signals include debug-format modules compiling with the expected vtable fields and object definitions visible where macros access `object->dbgfmt`. Runtime signals include selecting a debug format by keyword, rejecting unsupported combinations cleanly, generating line-map-driven debug bytecodes, directive registration, and leak-free destruction.
