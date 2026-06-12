# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/mmap.S

## Purpose

Implements Xtensa `mmap` syscall wrapper with page-offset validation.

## Important APIs/Data Structures

Exports `__mmap` and weak-aliases `mmap`. It defines `PAGE_SHIFT` and uses `SYS_ify(mmap2)`/syscall ABI conventions to pass six arguments.

## Control Flow

The wrapper checks that the byte offset is page aligned, shifts it to page units for `mmap2`, invokes the syscall, maps errors through `PSEUDO_END`, and returns the mapped address on success.

## Dependencies

Depends on `sysdep.h`, `<sys/syscall.h>`, Linux `mmap2` semantics, and Xtensa register argument layout.

## Integration Points

Integrated with libc memory mapping, dynamic loader support, malloc/no-MMU helpers, and exec allocation fallback paths.

## Risks

Wrong offset shifting causes incorrect mappings; missing validation can produce confusing kernel errors or ABI-incompatible behavior.

## Test/Build Signals

Signals are assembly success and mmap tests covering aligned offsets, invalid unaligned offsets, and six-argument syscall register placement.
