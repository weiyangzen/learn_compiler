# Research: sources/nasm/output/nulldbg.c

## Purpose
Provides the null debug format implementation used when no debug information is emitted.

## Important APIs/Data Structures
Exports no-op callbacks `null_debug_init`, `null_debug_linenum`, `null_debug_deflabel`, `null_debug_directive`, `null_debug_typevalue`, `null_debug_output`, and `null_debug_cleanup`, plus `null_debug_form` and `null_debug_arr`.

## Control Flow
Every callback either does nothing or ignores its parameters. `null_debug_form` wires these callbacks into the `dfmt` interface.

## Dependencies
Depends on `nasm.h`, `nasmlib.h`, and `outlib.h` for debug-format types and declarations.

## Integration Points
Referenced by output formats as their default debug format array/form when they do not support or have not selected real debug output.

## Risks
Because callbacks intentionally discard data, selecting this format when debug was expected silently omits debug information. Parameter casts must remain to keep warning-free builds.

## Test/Build Signals
Assembling without debug info should call through this path without output changes. Build warnings should remain clean for unused parameters.
