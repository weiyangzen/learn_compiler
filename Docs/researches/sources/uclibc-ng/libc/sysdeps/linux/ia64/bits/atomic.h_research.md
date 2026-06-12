# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/atomic.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/atomic.h` defines the architecture atomic integer types and inline atomic primitives used by libc internals. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `__arch_compare_and_exchange_bool_8_acq(mem`, `newval`, `oldval)`, `__arch_compare_and_exchange_bool_16_acq(mem`, `newval`, `oldval)`, `__arch_compare_and_exchange_bool_32_acq(mem`, `newval`, `oldval)`, `__arch_compare_and_exchange_bool_64_acq(mem`, `newval`, `oldval)`, `__arch_compare_and_exchange_val_8_acq(mem`, `newval`, `oldval)`, `__arch_compare_and_exchange_val_16_acq(mem`, `newval`, `oldval)`, `__arch_compare_and_exchange_val_32_acq(mem`, `newval`, `oldval)`, `__arch_compare_and_exchange_val_64_acq(mem`, `newval`, `oldval)`, `atomic_exchange_acq(mem`, `value)`, `atomic_exchange_rel(mem`, `value)`, `atomic_exchange_and_add(mem`, `value)`, `atomic_decrement_if_positive(mem)`, `atomic_bit_test_set(mem`, `bit)`, `atomic_full_barrier(). Typedefs include typedef int8_t atomic8_t`, `typedef uint8_t uatomic8_t`, `typedef int_fast8_t atomic_fast8_t`, `typedef uint_fast8_t uatomic_fast8_t`, `typedef int16_t atomic16_t`, `typedef uint16_t uatomic16_t. Build variables and targets include __result = __sync_fetch_and_add ((mem)`, `(int) (value));		      \`, `__val = (*__memp);							      \`, `__oldval = __val;						      \`, `__val = atomic_compare_and_exchange_val_acq (__memp,	__oldval - 1`, `\`, `__val = atomic_compare_and_exchange_val_acq (__memp,		      \`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

Direct dependencies visible in the file are `#include <stdint.h>`, `#include <ia64intrin.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is consumed indirectly by public libc headers such as `<fcntl.h>`, `<sys/mman.h>`, `<setjmp.h>`, `<sys/syscall.h>`, `<math.h>`, `or related wrappers; consumers should include those public headers rather than this bits/` file directly.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
