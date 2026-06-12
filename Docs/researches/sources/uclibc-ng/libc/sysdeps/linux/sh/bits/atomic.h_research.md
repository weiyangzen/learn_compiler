# Research: sources/uclibc-ng/libc/sysdeps/linux/sh/bits/atomic.h

## Purpose
This `sh` header supplies architecture-specific libc ABI details for the uClibc-ng Linux sysdeps layer.

## Important APIs/Data Structures
- Macros/constants: `rNOSP`, `__arch_compare_and_exchange_n`, `__arch_compare_and_exchange_val_8_acq`, `__arch_compare_and_exchange_val_16_acq`, `__arch_compare_and_exchange_val_32_acq`, `__arch_compare_and_exchange_val_64_acq`, `__arch_compare_and_exchange_bool_8_acq`, `__arch_compare_and_exchange_bool_16_acq`, `__arch_compare_and_exchange_bool_32_acq`, `__arch_compare_and_exchange_bool_64_acq`, `__arch_operate_old_new_n`, `__arch_exchange_and_add_8_int`, `__arch_exchange_and_add_16_int`, `__arch_exchange_and_add_32_int`, `__arch_exchange_and_add_64_int`, `atomic_exchange_and_add`, `__arch_operate_new_n`, `__arch_add_8_int`, `__arch_add_16_int`, `__arch_add_32_int`, `__arch_add_64_int`, `atomic_add`, `__arch_add_negative_8_int`, `__arch_add_negative_16_int`, `__arch_add_negative_32_int`, `__arch_add_negative_64_int`, `atomic_add_negative`, `__arch_add_zero_8_int`, and 16 more.
- Typedefs: `atomic8_t`, `uatomic8_t`, `atomic_fast8_t`, `uatomic_fast8_t`, `atomic16_t`, `uatomic16_t`, `atomic_fast16_t`, `uatomic_fast16_t`, `atomic32_t`, `uatomic32_t`, `atomic_fast32_t`, `uatomic_fast32_t`, `atomic64_t`, `uatomic64_t`, `atomic_fast64_t`, `uatomic_fast64_t`, `atomicptr_t`, `uatomicptr_t`, `atomic_max_t`, `uatomic_max_t`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: `stdint.h`. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sh` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
