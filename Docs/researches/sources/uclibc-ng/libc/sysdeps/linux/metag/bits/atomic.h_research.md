# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/bits/atomic.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/bits/atomic.h` defines architecture-specific atomic scalar typedefs and compare/exchange or barrier primitives used by libc internals. The file has 66 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

C function-like declarations or definitions found in the file include `void __metag_link_error (void);`, `__asm__ __volatile__("": : :"memory")`, `register __typeof (oldval) a_newval __asm__ ("D0Ar2") = (newval);`, `register __typeof (mem) a_ptr __asm__ ("D1Ar3") = (mem);`, `register __typeof (oldval) a_oldval __asm__ ("D0Ar4") = (oldval);. Important preprocessor definitions include atomic_full_barrier`, `__arch_compare_and_exchange_val_8_acq`, `__arch_compare_and_exchange_val_16_acq`, `__arch_compare_and_exchange_val_32_acq`, `__arch_compare_and_exchange_val_64_acq. Important data structures and typedefs include typedef int8_t atomic8_t;`, `typedef uint8_t uatomic8_t;`, `typedef int_fast8_t atomic_fast8_t;`, `typedef uint_fast8_t uatomic_fast8_t;`, `typedef int32_t atomic32_t;`, `typedef uint32_t uatomic32_t;`, `typedef int_fast32_t atomic_fast32_t;`, `typedef uint_fast32_t uatomic_fast32_t;`, `typedef intptr_t atomicptr_t;`, `typedef uintptr_t uatomicptr_t;`, `typedef intmax_t atomic_max_t;`, `typedef uintmax_t uatomic_max_t;. The file directly includes or imports #include <stdint.h>`, `#include <sysdep.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <stdint.h>`, `#include <sysdep.h>. It also depends on the metag Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of metag` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is metag`.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
