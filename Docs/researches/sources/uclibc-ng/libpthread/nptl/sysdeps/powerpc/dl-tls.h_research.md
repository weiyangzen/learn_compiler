# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/powerpc/dl-tls.h

## Purpose
This `powerpc` TLS dynamic-linker header defines architecture-specific TLS relocation helpers and declares the `__tls_get_addr` entry point used by compiler-emitted TLS access sequences. It sets sentinel values such as `TLS_DTV_UNALLOCATED` and, on some ABIs, offset macros for thread-pointer-relative and DTV-relative addressing.

## Important APIs/Data Structures
- Declares or participates in declaring `__tls_get_addr(tls_index *ti)` when present.
- Important macros in this file: `TLS_TP_OFFSET`, `TLS_DTV_OFFSET`, `TLS_TPREL_VALUE`, `TLS_DTPREL_VALUE`, `GET_ADDR_OFFSET`, `__TLS_GET_ADDR`, `TLS_DTV_UNALLOCATED`.
- Include dependencies in this file: none visible in this file.

## Control Flow
- Header-only file; runtime flow occurs in architecture `libc-tls.c` wrappers and generic TLS allocation code.
- TLS access call sites pass a module/offset descriptor to `__tls_get_addr`, which returns the per-thread address after applying the architecture macros from this header.

## Dependencies
- Depends on `tls_index`, `dtv_t`, and TLS layout macros supplied by the TLS headers included for the active architecture.
- Offset-style ABIs depend on constants such as `TLS_TP_OFFSET`, `TLS_DTV_OFFSET`, `GET_ADDR_OFFSET`, or `__TLS_GET_ADDR` when defined here.

## Integration Points
- Included by architecture `libc-tls.c` after generic static TLS setup to define or adapt `__tls_get_addr`.
- Coordinates with the architecture `tls.h` layout (`TLS_TCB_AT_TP` or `TLS_DTV_AT_TP`) and with compiler-emitted TLS access ABI.

## Risks
- Incorrect offset constants return addresses shifted from the intended TLS object, causing per-thread data corruption.
- Calling convention attributes around `__tls_get_addr` must match compiler expectations for the architecture.
- A delegation-only header relies on include-path ordering; wrong ordering can select an incompatible TLS contract.

## Test/Build Signals
- Build shared and static TLS users for the target architecture and verify `__tls_get_addr` links with the expected calling convention.
- Runtime smoke tests should use `__thread` variables across multiple threads and dynamically loaded modules when supported.
