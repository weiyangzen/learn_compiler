# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/crt0.c

## Purpose
This C source implements target-specific runtime support for the RTEMS Newlib system port. It provides the target-side shim expected by the C library, translating a standard libc entry point or helper into the target trap ABI, local emulation, or low-level device operation. The file is 237 lines / 11325 bytes.

## Important APIs/Data Structures
Visible functions/prototypes:
- `rtems_provides_crt0`
- `rtems_gxx_once`
- `rtems_gxx_key_create`
- `rtems_gxx_key_delete`
- `rtems_gxx_getspecific`
- `rtems_gxx_setspecific`
- `rtems_gxx_mutex_init`
- `rtems_gxx_mutex_lock`
- `rtems_gxx_mutex_trylock`
- `rtems_gxx_mutex_unlock`
- `rtems_gxx_recursive_mutex_init`
- `rtems_gxx_recursive_mutex_lock`
- `rtems_gxx_recursive_mutex_trylock`
- `rtems_gxx_recursive_mutex_unlock`

Local macros/constants:
- `RTEMS_STUB(ret, func, body)` = `\`

## Control Flow
The normal path marshals arguments into direct C logic or target helper calls, receives a return value, and lets the wrapper or target convention expose success/failure. Simple wrappers have little internal branching beyond error handling or forwarding.

## Dependencies
Visible includes are `<sys/lock.h>`, `<sys/stat.h>`, `<sys/uio.h>`, `<assert.h>`, `<reent.h>`, `<signal.h>`, `<stdlib.h>`, `<time.h>`, `<unistd.h>`, `<machine/_arc4random.h>`, `<machine/_libatomic.h>`. These are compile-time dependencies; only files in this work item were inspected for this report. The visible syscall binding is no explicit SYS_* token visible. External trap helpers, errno storage, standard structs, and linker symbols are integration dependencies rather than implementations inside this file.

## Integration Points
This file links against the target trap assembly/helper and the Newlib libc namespace. Applications reach it indirectly through the standard API or underscored syscall wrapper; the build fragment for the same target controls whether this object is present in the target library.

## Risks
- The wrapper must match the target calling convention and syscall number table exactly; argument order or width mistakes can silently call the wrong service.

## Test/Build Signals
Build signals include compiling this source for the RTEMS target and linking a program that references the corresponding libc symbol. Runtime or simulator smoke tests should exercise success and failure paths, confirm errno behavior where present, and verify that trap/helper symbols resolve.
