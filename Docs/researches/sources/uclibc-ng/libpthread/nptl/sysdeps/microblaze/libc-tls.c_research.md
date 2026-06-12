# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/microblaze/libc-tls.c

## Purpose
This file provides the `microblaze` architecture's libc-side TLS entry point by including the generic static TLS setup and then defining the architecture-visible `__tls_get_addr` wrapper. The wrapper is needed for TLS models where compiler-generated code calls into libc to resolve a module/offset pair.

## Important APIs/Data Structures
- Includes `sysdeps/generic/libc-tls.c`, so it inherits `__libc_setup_tls`, `_dl_tls_setup`, static DTV setup, and fake link-map initialization.
- Includes `dl-tls.h` for `tls_index`, `GET_ADDR_OFFSET`, and `__tls_get_addr` ABI details.
- Functions/symbols visible in this file: `__tls_get_addr`.

## Control Flow
- Compilation first pulls in generic TLS startup code for statically linked libc.
- The local `__tls_get_addr(tls_index *ti)` returns the address for `ti` by applying this architecture's `GET_ADDR_OFFSET`/TLS DTV convention to the current thread's DTV entry.
- There is no independent allocator here; allocation and DTV initialization come from the included generic implementation.

## Dependencies
- Depends on the generic TLS C file and the `microblaze` `dl-tls.h`/`tls.h` contract.
- Requires architecture TLS layout macros to match how `__libc_setup_tls` installs the DTV and thread pointer.

## Integration Points
- Selected by `microblaze/Makefile.arch` through `libc_arch_a_CSRC = libc-tls.c` on architectures that list it.
- Supplies the libc archive TLS resolver used by static programs and by architecture TLS access sequences.

## Risks
- Including a C implementation file means macro definitions before and after the include affect generated code; order is part of the ABI contract.
- A wrong `GET_ADDR_OFFSET` or DTV index convention causes silent TLS address corruption.
- The wrapper comments often note that linker TLS optimizations are not required; if toolchain behavior changes, this resolver path must still match emitted code.

## Test/Build Signals
- Build a static program using `__thread` variables for `microblaze` and confirm `__tls_get_addr` resolves.
- Multi-thread tests should verify each thread observes independent TLS storage.
