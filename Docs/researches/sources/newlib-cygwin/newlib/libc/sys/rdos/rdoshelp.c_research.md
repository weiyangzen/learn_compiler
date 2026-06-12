# Research: sources/newlib-cygwin/newlib/libc/sys/rdos/rdoshelp.c

## Purpose
This C source implements target-specific runtime support for the target Newlib system port. It provides the target-side shim expected by the C library, translating a standard libc entry point or helper into the target trap ABI, local emulation, or low-level device operation. The file is 163 lines / 4441 bytes.

## Important APIs/Data Structures
Visible functions/prototypes:
- `get_impure_data_size`
- `sizeof`
- `__rdos_thread_once`
- `__rdos_thread_mutex_init`
- `RdosCreateSection`
- `__rdos_thread_mutex_lock`
- `__rdos_thread_mutex_trylock`
- `__rdos_thread_mutex_unlock`
- `__init_rdos`

## Control Flow
The normal path marshals arguments into direct C logic or target helper calls, receives a return value, and lets the wrapper or target convention expose success/failure. Simple wrappers have little internal branching beyond error handling or forwarding.

## Dependencies
Visible includes are `<reent.h>`, `<rdos.h>`, `<stdio.h>`. These are compile-time dependencies; only files in this work item were inspected for this report. The visible syscall binding is no explicit SYS_* token visible. External trap helpers, errno storage, standard structs, and linker symbols are integration dependencies rather than implementations inside this file.

## Integration Points
This file links against the target trap assembly/helper and the Newlib libc namespace. Applications reach it indirectly through the standard API or underscored syscall wrapper; the build fragment for the same target controls whether this object is present in the target library.

## Risks
- The wrapper must match the target calling convention and syscall number table exactly; argument order or width mistakes can silently call the wrong service.

## Test/Build Signals
Build signals include compiling this source for the target target and linking a program that references the corresponding libc symbol. Runtime or simulator smoke tests should exercise success and failure paths, confirm errno behavior where present, and verify that trap/helper symbols resolve.
