# Research: sources/newlib-cygwin/newlib/libc/misc/fini.c

## Purpose
`fini.c` implements `__libc_fini_array`, the Newlib routine that runs ELF finalization-array callbacks during program shutdown when init/fini array support is enabled.

## Important APIs/data structures
The public internal symbol is `__libc_fini_array`. It refers to weak linker-provided arrays `__fini_array_start` and `__fini_array_end`, each containing function pointers. When `_HAVE_INIT_FINI` is defined, it also calls the legacy `_fini` function.

## Control flow
Under `_HAVE_INITFINI_ARRAY`, the function computes the number of finalizer entries and calls them in reverse order, from the last array element down to the first. After array finalizers, it optionally calls `_fini`.

## Dependencies
The file includes `<sys/types.h>` for `size_t`. It depends on the linker script defining or weakly tolerating the array boundary symbols and on startup/shutdown code invoking `__libc_fini_array` at the correct time.

## Integration points
This routine pairs with `init.c` and participates in the C runtime lifecycle for ELF targets. It is typically called by crt0 or exit handling code to run C++ destructors and other registered finalizers.

## Risks
The order is observable: reversing it incorrectly can break destructor dependencies. Missing linker symbols or incorrect section ordering can skip callbacks or call invalid addresses. `_HAVE_INITFINI_ARRAY` gates the entire implementation, so configuration must match the target's runtime model.

## Test/build signals
Build signals include resolved weak array boundaries or correct weak handling. Runtime tests should place multiple functions in `.fini_array`, verify reverse execution order, and verify optional `_fini` invocation when `_HAVE_INIT_FINI` is enabled.
