# Research: sources/valgrind/none/tests/x86-solaris/coredump_single_thread_sse_mdb

## Purpose
Normalizes mdb output for the Solaris/x86 SSE-register coredump test.

## Important APIs/Data Structures
Uses `/usr/bin/mdb`, `::status`, `::fpregs`, Perl, and sed.

## Control Flow
The script prints normalized status, then filters `::fpregs` output to only `%xmm` register lines.

## Dependencies
Depends on mdb and a generated `vgcore.*` from `coredump_single_thread_sse.c`.

## Integration Points
This is the post-test bridge between raw core files and expected SSE register text.

## Risks
If mdb changes `%xmm` formatting or illumos differs from Solaris, expected variants must be maintained.

## Test/Build Signals
Expected output has `---Status---` and `---SSE Registers---` sections.
