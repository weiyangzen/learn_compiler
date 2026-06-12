# Research: sources/valgrind/exp-bbv/tests/x86-linux/ll.S

## Purpose
i386 Linux deterministic `linux_logo` assembly workload used to generate a rich exp-bbv profile.

## Important APIs/Data Structures
Exports `_start`, includes `logo.include`, defines syscall and uname/sysinfo offsets, and uses global buffers such as `out_buffer`, `text_buf`, and `disk_buffer`. The LZSS decompressor is implemented directly in x86 registers, with `%esi` reading compressed data and `%edi` writing output.

## Control Flow
The program decompresses logo bytes using flag-driven literal or offset/length paths, prints the result, builds version and system information lines by concatenating static strings, scans static CPU-info-like data, and prints centered output. Original nondeterministic uname and `/proc` reads remain commented out.

## Dependencies
Depends on GNU i386 assembler syntax, `logo.include`, Linux `int $0x80` syscalls, and static freestanding linking.

## Integration Points
Built as `ll` in the x86 Linux exp-bbv test directory. The resulting stdout and BBV output are checked by architecture-specific expected files and stderr filters.

## Risks
This test is instruction-shape sensitive. Changes to helper routines, comments restored as syscalls, or assembler differences can change BBV results. The code also works around historical binutils syntax issues.

## Test/Build Signals
Expected signals are stable logo stdout, no unexpected stderr after filtering, and matching exp-bbv post output.
