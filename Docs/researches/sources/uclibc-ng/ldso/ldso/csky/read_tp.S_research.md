# Research: sources/uclibc-ng/ldso/ldso/csky/read_tp.S

## Purpose
Implements C-SKY `__read_tp`, returning the current thread pointer for libc/ldso TLS users.

## Important APIs/Data Structures
Exports or hides `__read_tp` depending on `NOT_IN_libc`. Uses `ENTRY`/`END` macros from `sysdep.h`. ABI v2 reads the `tls` register into `a0`; older ABI uses `trap 3`.

## Control Flow
The function loads the thread pointer using the ABI-specific mechanism and returns immediately with `rts`.

## Dependencies
Depends on C-SKY TLS ABI and `sysdep.h` assembler macros.

## Integration Points
Used by TLS runtime support to obtain the thread pointer for C-SKY.

## Risks
Trap-based ABI v1 behavior depends on kernel support. Visibility differs between libc and non-libc builds, so symbol export expectations must match the build target.

## Test/Build Signals
Assembler success covers ABI-specific syntax. Runtime validation is TLS access returning data relative to the correct thread pointer.
