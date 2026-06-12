# Research: sources/valgrind/none/tests/amd64-solaris/coredump_single_thread_sse_mdb

## Purpose
Post-processes the SSE core-dump test with Solaris `mdb`, focusing on status and XMM register output.

## Important APIs/Data Structures
Uses `/usr/bin/mdb vgcore.*` with `::status` and `::fpregs`. Perl normalizes file and address fields; `perl -n -e '/^%xmm/ && print $_;'` selects only XMM register lines.

## Control Flow
The script prints a status section, filters `::status`, prints an SSE register section, runs `::fpregs`, and emits only lines beginning with `%xmm`.

## Dependencies
Depends on `/bin/sh`, `/usr/bin/mdb`, `perl`, `sed`, a generated `vgcore.*`, and debugger support for `::fpregs`.

## Integration Points
Used as the post-test checker for `coredump_single_thread_sse`. Distributed and wired by `amd64-solaris/Makefile.am`.

## Risks
`mdb` output format and XMM register naming can vary across Solaris/illumos versions. The core glob can select unintended files if cleanup fails.

## Test/Build Signals
Expected output includes normalized status plus `%xmm0` through `%xmm15` values. Missing XMM lines or command errors indicate a failed core-register capture path.
