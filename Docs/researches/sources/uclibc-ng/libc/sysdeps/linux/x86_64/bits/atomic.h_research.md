# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/atomic.h

## Purpose

`bits/atomic.h` implements x86_64 atomic primitive macros using lock-prefixed instructions and compare/exchange helpers.

## Important APIs and Data Structures

Visible declarations include macros `LOCK_PREFIX`, `__arch_compare_and_exchange_val_8_acq`, `__arch_compare_and_exchange_val_16_acq`, `__arch_compare_and_exchange_val_32_acq`, `__arch_compare_and_exchange_val_64_acq`, `atomic_exchange_acq`, `atomic_exchange_and_add`, `atomic_add`, `atomic_add_negative`, `atomic_add_zero`, `atomic_increment`, `atomic_increment_and_test`, `atomic_decrement`, `atomic_decrement_and_test`, `atomic_bit_set`, `atomic_bit_test_set`, `atomic_delay`, `types or tagged layouts atomic8_t`, `uatomic8_t`, `atomic_fast8_t`, `uatomic_fast8_t`, `atomic16_t`, `uatomic16_t`, `atomic_fast16_t`, `uatomic_fast16_t`, `atomic32_t`, `uatomic32_t`, `atomic_fast32_t`, `uatomic_fast32_t`, `atomic64_t`, `uatomic64_t`, `atomic_fast64_t`, `uatomic_fast64_t`, `atomicptr_t`, `uatomicptr_t`, `and 2 more`, `functions none detected`, `and assembly/public labels none detected. Direct include inputs are stdint.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the atomic integer typedefs and lock-prefixed read-modify-write macros visible to libc internals or applications; notable gates are `LOCK_PREFIX`, `UP`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `stdint.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Atomic memory ordering and operand-size constraints are the critical risk. A macro that compiles with the wrong constraint can create data races or invalid code in multithreaded libc users.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
