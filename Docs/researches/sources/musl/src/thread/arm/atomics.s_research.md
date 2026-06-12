# Research: sources/musl/src/thread/arm/atomics.s

## Purpose
This assembly source provides `arm` out-of-line atomic primitives for musl synchronization code.

## Important APIs/data structures
exported/global labels: `__a_barrier_dummy`, `__a_barrier_oldkuser`, `__a_barrier_v6`, `__a_barrier_v7`, `__a_cas_dummy`, `__a_cas_v6`, `__a_cas_v7`, `__a_gettp_cp15`, `__a_barrier_ptr`, `__a_cas_ptr`, `__a_gettp_ptr`; important registers mentioned: `lr`, `r0`, `r1`, `r2`, `r3`, `sp`; notable instructions/directives include `bx`, `push`, `mov`, `ldr`, `bl`, `pop`, `mcr`, `dmb`, `subs`, `streq`, `strexeq`, `teqeq`, `beq`, `mrc`.

## Control flow
each exported helper performs the architecture atomic sequence, retries on failed exclusive/CAS operations, and returns the requested old or new value.

## Dependencies
target architecture assembler, calling convention, and musl symbol visibility macros.

## Integration points
linked only for the matching musl architecture subdirectory; used by shared thread synchronization primitives when inline atomics are unavailable or centralized.

## Risks
register assignment, stack alignment, and callee-saved preservation must exactly match the architecture ABI.

## Test/build signals
build signal: assembled only by the matching musl architecture build; runtime signal: thread creation, cancellation, TLS, atomic, or pipe tests on that architecture should exercise this wrapper.
