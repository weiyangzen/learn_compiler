# Research: sources/newlib-cygwin/libgloss/arm/redboot-syscalls.c

## Purpose
This file implements newlib syscall stubs for ARM programs running under RedBoot.

## Important APIs/Data Structures
The private naked `__syscall(int func_no, ...)` issues the RedBoot SWI. Public stubs include `_close`, `_exit`, `_stat`, `_fstat`, `_gettimeofday`, `_isatty`, `_kill`, `_lseek`, `_open`, `_write`, `print`, `_raise`, `_read`, `_sbrk`, `_times`, `_rename`, `_unlink`, `_system`, and `__get_memtop`. It uses `heap_ptr`, linker symbol `end`, `struct stat`, `struct tms`, `clock_t`, and `errno`.

## Control Flow
Most stubs call `__syscall` with a `SYS_*` number, translate negative results to `errno`, and return either the result or `-1`. `_exit` loops issuing `SYS_exit`. `_kill` exits when killing pid 1. `_sbrk` advances a simple heap pointer from `end`. `_times` asks RedBoot for user time and fills zeroes for other fields. `__get_memtop` calls `SYS_meminfo` and returns the reported top memory address.

## Dependencies
It includes `<stdlib.h>`, `<sys/stat.h>`, `<sys/times.h>`, `<errno.h>`, and `syscall.h`. The SWI immediate differs for Thumb and ARM.

## Integration Points
It supplies the syscall layer used by `redboot-crt0.S` and newlib. RedBoot or a simulator must understand the syscall numbers from `syscall.h` plus `SYS_meminfo`.

## Risks
The naked syscall function relies on exact register/link-register handling. `_sbrk` has no heap limit or collision check. Several stubs are minimal and may not match full POSIX behavior, notably `_raise`, `_kill`, and `_system`.

## Test/Build Signals
Compile checks should cover ARM and Thumb SWI encodings. Runtime tests under RedBoot should validate errno conversion, file I/O, `_sbrk` growth, `_times`, and `__get_memtop`.
