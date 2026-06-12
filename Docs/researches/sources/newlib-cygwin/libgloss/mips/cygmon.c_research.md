# Research: sources/newlib-cygwin/libgloss/mips/cygmon.c

## Purpose
Cygmon monitor glue for basic I/O, raw byte console access, generic syscall dispatch, and memory-size discovery.

## Important APIs/data structures
Exports `write`, `read`, `outbyte`, `inbyte`, `sysCall`, and `get_mem_info`. Uses local `struct s_mem` and syscall IDs from `syscall.h`, plus `SYS_meminfo` defined locally.

## Control flow
`write` and `read` forward to `sysCall` with monitor operation numbers. `sysCall` moves the operation and three parameters into MIPS argument registers, executes `syscall`, and returns `$2`. `get_mem_info` asks Cygmon for total and top memory and stores total size.

## Dependencies
Depends on `syscall.h`, Cygmon syscall ABI, and inline MIPS assembly.

## Integration points
Used with `crt0_cygmon.S` and generic libgloss syscalls that expect `read`, `write`, `inbyte`, `outbyte`, or `get_mem_info`.

## Risks
Inline assembly assumes register numbers and monitor calling convention. `numbanks` is assigned but unused, indicating the wrapper ignores multi-bank detail.

## Test/build signals
Runtime validation should verify console read/write and memory info under Cygmon. Cross-compilation must use non-MIPS16 mode for syscall assembly compatibility.
