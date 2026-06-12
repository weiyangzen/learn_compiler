# Research: sources/newlib-cygwin/newlib/libc/sys/mmixware/access.c

## Purpose
This C source implements access permission checks for the target Newlib system port. It provides the target-side shim expected by the C library, translating a standard libc entry point or helper into the target trap ABI, local emulation, or low-level device operation. The file is 43 lines / 1285 bytes.

## Important APIs/Data Structures
Visible functions/prototypes:
- `case`
- `access`
- `Copyright`

## Control Flow
The function probes file status/openability to approximate access checks, so it is local compatibility logic rather than a direct trap wrapper in the visible source.

## Dependencies
Visible includes are `<fcntl.h>`, `<sys/stat.h>`, `<unistd.h>`, `"sys/syscall.h"`, `<errno.h>`. These are compile-time dependencies; only files in this work item were inspected for this report. The visible syscall binding is no explicit SYS_* token visible. External trap helpers, errno storage, standard structs, and linker symbols are integration dependencies rather than implementations inside this file.

## Integration Points
This file links against the target trap assembly/helper and the Newlib libc namespace. Applications reach it indirectly through the standard API or underscored syscall wrapper; the build fragment for the same target controls whether this object is present in the target library.

## Risks
- The wrapper must match the target calling convention and syscall number table exactly; argument order or width mistakes can silently call the wrong service.
- Error mapping depends on target return conventions; inconsistent sign or errno handling can report incorrect failures.
- The implementation is intentionally minimal, so callers may observe reduced semantics compared with a full host OS.

## Test/Build Signals
Build signals include compiling this source for the target target and linking a program that references the corresponding libc symbol. Runtime or simulator smoke tests should exercise success and failure paths, confirm errno behavior where present, and verify that trap/helper symbols resolve.
