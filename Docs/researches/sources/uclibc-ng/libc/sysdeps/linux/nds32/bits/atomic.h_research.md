# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/bits/atomic.h

## Purpose
Provides NDS32 Linux atomic type aliases and inline atomic operation macros used by libc internals.

## Important APIs/Data Structures
The important surface includes macros/constants `_NDS32_BITS_ATOMIC_H`, `atomic_full_barrier()`, `atomic_read_barrier()`, `atomic_write_barrier()`, `atomic_exchange_acq(mem`, `newval)`, `atomic_compare_and_exchange_val_acq(mem`, `newval`, `oldval)`, `atomic_compare_and_exchange_bool_acq(mem`, `newval`, `oldval); typedefs atomic8_t`, `uatomic8_t`, `atomic_fast8_t`, `uatomic_fast8_t`, `atomic16_t`, `uatomic16_t`, `atomic_fast16_t`, `uatomic_fast16_t`, and 12 more.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<stdint.h>`.

## Dependencies
direct includes `<stdint.h>`; the `nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated through public libc headers that include architecture `<bits/...>` fragments; applications normally do not include it directly unless the guard permits it.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
