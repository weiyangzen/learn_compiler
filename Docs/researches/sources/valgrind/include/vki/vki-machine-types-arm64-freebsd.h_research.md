# Research: sources/valgrind/include/vki/vki-machine-types-arm64-freebsd.h

## Purpose

`vki-machine-types-arm64-freebsd.h` defines Valgrind's ARM64 FreeBSD machine-level scalar aliases. It provides the target kernel type widths needed by FreeBSD VKI headers while avoiding direct dependency on host FreeBSD system headers.

## Important APIs and Data Structures

This file exports typedefs only. Public fixed-width and pointer aliases include `vki_int8_t`, `vki_uint8_t`, `vki_int16_t`, `vki_uint16_t`, `vki_int32_t`, `vki_uint32_t`, `vki_int64_t`, `vki_uint64_t`, `vki_uintptr_t`, and `vki_intptr_t`. Kernel-style aliases include `__vki_clock_t`, `__vki_cpumask_t`, `__vki_caddr_t`, `__vki_double_t`, `__vki_float_t`, `__vki_intfptr_t`, `__vki_intmax_t`, `__vki_ptrdiff_t`, `__vki_register_t`, `__vki_segsz_t`, `__vki_size_t`, `__vki_ssize_t`, `__vki_time_t`, `__vki_uintfptr_t`, `__vki_uintmax_t`, `__vki_u_register_t`, `__vki_vm_offset_t`, `__vki_vm_ooffset_t`, `__vki_vm_paddr_t`, `__vki_vm_pindex_t`, and `__vki_vm_size_t`.

## Control Flow

There is no runtime behavior. The include guard `VKI_MACHINE_TYPES_ARM64_FREEBSD_H` is the only compile-time control mechanism, preventing repeated definitions.

## Dependencies

The file contains no includes. It depends on the target ABI assumption that ARM64 FreeBSD uses 64-bit `long` and `unsigned long` for pointer-width, register, size, and VM address types. It also assumes downstream headers will include this before using the `__vki_*` machine aliases.

## Integration Points

This header is consumed by the FreeBSD ARM64 VKI stack in Valgrind. Its typedefs become the foundation for later syscall payload structures, process/thread state descriptions, VM parameters, and ioctl/stat/signal structures. It mirrors the AMD64 FreeBSD machine-type pattern, which keeps FreeBSD 64-bit ports consistent across architecture-specific include paths.

## Risks

The largest risk is silent ABI mismatch. Because this file is only typedefs, compilation can succeed even if a typedef no longer matches FreeBSD's real kernel ABI. Any wrong width for `__vki_time_t`, `__vki_size_t`, pointer-sized aliases, or register aliases can mis-size downstream structs and corrupt Valgrind's syscall memory annotations. The comments inherited from the machine-type source, such as `QQQ 32 on 64`, indicate fields that deserve targeted verification when updating FreeBSD support.

## Test and Build Signals

Build signals include successful Valgrind compilation for the ARM64 FreeBSD target and absence of typedef conflicts when included through higher-level VKI headers. Stronger validation comes from comparing downstream structure sizes and offsets with ARM64 FreeBSD kernel headers, especially for structs involving time, size, VM addresses, and register fields. Runtime signals are syscall tests involving file metadata, signal contexts, VM operations, and ptrace-like interfaces on ARM64 FreeBSD.
