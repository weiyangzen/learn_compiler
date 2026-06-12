# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/perprocess.h

Purpose: Exposes Cygwin per-process user data to the runtime and fixes its expected size. This is part of the ABI boundary between application static data and Cygwin DLL initialization.

Important APIs/data structures: The key extern is `struct per_process __cygwin_user_data`, with `user_data` defined as its address. `SIZEOF_PER_PROCESS` is fixed at `41 * 8` and is used to detect accidental structure-size changes.

Control flow: No runtime logic is implemented. The file creates a stable symbol and macro contract that initialization code can use to locate and validate per-process metadata.

Dependencies: Includes `<sys/cygwin.h>` for `struct per_process`. It uses `extern "C"` guards to expose the symbol with C linkage from C++ sources.

Integration points: `winsup.h` declares DLL startup functions that take `per_process *`; thread interfaces and process initialization code consume `user_data`. The size macro is a build/ABI guard for changes to the `per_process` structure.

Risks: Changing `SIZEOF_PER_PROCESS` or the underlying structure layout can break binary compatibility with applications or startup code. The comment directs developers to use fillers or reserved entries rather than changing the size.

Test/build signals: Build should fail if `struct per_process` is unavailable. ABI tests should verify the expected size, startup initialization through `user_data`, and compatibility with applications linked against the Cygwin runtime.
