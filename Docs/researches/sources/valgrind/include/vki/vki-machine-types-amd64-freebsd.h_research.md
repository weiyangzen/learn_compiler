# Research: sources/valgrind/include/vki/vki-machine-types-amd64-freebsd.h

## Purpose

`vki-machine-types-amd64-freebsd.h` defines the AMD64 FreeBSD machine-level scalar and kernel-private type aliases used by Valgrind's FreeBSD VKI headers. It is a small ABI bridge, translating FreeBSD `_types.h` concepts into `vki_` and `__vki_` typedefs without including host system headers.

## Important APIs and Data Structures

The exported surface is entirely typedef-based. It defines fixed-width integer aliases such as `vki_int8_t`, `vki_uint8_t`, `vki_int16_t`, `vki_uint16_t`, `vki_int32_t`, `vki_uint32_t`, `vki_int64_t`, `vki_uint64_t`, `vki_uintptr_t`, and `vki_intptr_t`. It also defines FreeBSD internal aliases including `__vki_clock_t`, `__vki_cpumask_t`, `__vki_caddr_t`, `__vki_double_t`, `__vki_float_t`, `__vki_intfptr_t`, `__vki_intmax_t`, `__vki_ptrdiff_t`, `__vki_register_t`, `__vki_segsz_t`, `__vki_size_t`, `__vki_ssize_t`, `__vki_time_t`, `__vki_uintfptr_t`, `__vki_uintmax_t`, `__vki_u_register_t`, `__vki_vm_offset_t`, `__vki_vm_ooffset_t`, `__vki_vm_paddr_t`, `__vki_vm_pindex_t`, and `__vki_vm_size_t`.

## Control Flow

There is no runtime control flow. The only control structure is the include guard `VKI_MACHINE_TYPES_AMD64_FREEBSD_H`, which prevents duplicate typedef definitions during compilation.

## Dependencies

The file has no textual includes. It depends on the compiler's C scalar type model matching AMD64 FreeBSD expectations: `long` and `unsigned long` are used for 64-bit integer, pointer, size, register, virtual address, and time-related aliases. Downstream FreeBSD VKI headers depend on these typedef names being available before they define structs or syscall-facing constants.

## Integration Points

This header integrates with the broader FreeBSD VKI include chain for Valgrind's AMD64 FreeBSD target. Higher-level FreeBSD kernel-interface headers use these typedefs to describe `struct stat`, signal, VM, ptrace, syscall, and device ioctl payloads in target ABI terms. It also aligns naming with Linux VKI headers by using `vki_` for public target types and `__vki_` for underlying kernel-style aliases.

## Risks

The risk is almost entirely layout and width drift. If FreeBSD changes a machine type, or if Valgrind builds this under an unexpected compiler data model, every downstream structure using `__vki_size_t`, `__vki_time_t`, `__vki_register_t`, or VM address aliases can become incorrectly sized. The comments `QQQ 32 on 64` and `QQQ int64 for PAE` mark areas where historical uncertainty or cross-mode compatibility may need rechecking before extending ABI coverage.

## Test and Build Signals

Primary signals are successful AMD64 FreeBSD target builds and compile-time checks in downstream VKI structs that consume these aliases. Good validation would compare `sizeof` and field offsets for representative FreeBSD kernel-interface structs against FreeBSD headers on an AMD64 system. Failures usually surface as duplicate typedef errors, missing `__vki_*` names, or mismatched syscall/ioctl argument decoding in Valgrind tests.
