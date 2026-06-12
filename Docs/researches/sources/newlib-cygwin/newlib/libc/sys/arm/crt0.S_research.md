# Research: sources/newlib-cygwin/newlib/libc/sys/arm/crt0.S

## Purpose
This assembly file supplies startup entry and low-level target glue for the target Newlib system port. It defines architecture-level symbols that C code cannot express directly, such as reset/start entry points, trap-call bridges, stack setup, or byte I/O instructions.

## Important APIs/Data Structures
Visible exported/entry labels and symbols are:
- `http`
- `__change_mode`
- `change_back`
- `HeapBase`
- `HeapLimit`
- `__stack_base__`
- `StackLimit`
- `CommandLine`
- `AngelSWIArgs`

Visible preprocessor definitions are:
- `CONCAT(a, b)` = `CONCAT2(a, b)`
- `CONCAT2(a, b)` = `a ## b`
- `FUNCTION( name )` = `CONCAT (__USER_LABEL_PREFIX__, name)`
- `_init` = `__libc_init_array`
- `_fini` = `__libc_fini_array`

## Control Flow
Control flow is linear assembly around exported labels. Startup files set registers or stack state and transfer into C runtime or application entry points; trap bridge files package arguments according to the target calling convention, execute the software interrupt/trap instruction, then return to the C wrapper. Port I/O helpers perform small instruction sequences around special or memory-mapped I/O access.

## Dependencies
Visible includes are `"newlib.h"`, `"arm.h"`, `"swi.h"`. These are compile-time dependencies; only files in this work item were inspected for this report. It also depends on the assembler syntax and calling convention for the target target. Symbols referenced but not defined here are link-time integration points.

## Integration Points
C syscall wrappers and startup code integrate with this file through the exported labels listed above. The target linker script and C runtime expect startup labels or trap labels to have exact names and calling conventions.

## Risks
- Register save/restore mistakes can corrupt caller state across syscall or startup boundaries.
- Entry symbol naming is ABI-sensitive; changing leading underscores or global labels breaks linkage.
- Startup code has little safety net: stack, data, bss, and constructor sequencing errors generally surface as early boot failures.

## Test/Build Signals
Build signals include successful assembly for the target triple and link tests that resolve the exported labels from the C wrappers or runtime. Runtime or simulator smoke tests should exercise process startup and at least one syscall path that crosses the trap bridge.
