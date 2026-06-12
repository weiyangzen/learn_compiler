# Research: sources/musl/src/env/__libc_start_main.c

## Purpose
Implements libc process startup: captures environment and auxv, initializes TLS and stack protection, applies secure-exec checks, runs constructors, and calls application `main`.

## Important APIs/Data Structures
The primary C symbols defined here are `dummy`, `dummy1`, `__init_libc`, `libc_start_init`, `__libc_start_main`, `libc_start_main_stage2`. Weak aliases visible in the source are `dummy, _init`, `dummy1, __init_ssp`, `libc_start_init, __libc_start_init`. Important compile-time helpers/macros are `AUX_CNT`. The file has 98 source lines, so its build footprint is medium within this subset.

## Control Flow
The implementation walks the process environment vector or startup auxv data, mutates pointer arrays only after validating names/allocation, and uses weak hooks for optional cleanup coordination. Notable calls include `__syscall`, `syscall`, `__init_tls`, `__init_ssp`, `exit`, `weak_alias`.

## Dependencies
Direct includes: `elf.h`, `poll.h`, `fcntl.h`, `signal.h`, `unistd.h`, `syscall.h`, `atomic.h`, `libc.h`. It depends on musl syscall wrappers for kernel interaction. It also depends on the internal `libc` state contract.

## Integration Points
Integrates with ABI compatibility through weak aliases: `dummy, _init`, `dummy1, __init_ssp`, `libc_start_init, __libc_start_init`. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Environment mutation can invalidate pointers held by callers and must preserve allocation ownership and secure-exec behavior.

## Test/Build Signals
Run startup/env mutation tests for duplicate names, invalid names, unset/clear behavior, secure_getenv under secure mode, and TLS startup smoke tests where applicable.
