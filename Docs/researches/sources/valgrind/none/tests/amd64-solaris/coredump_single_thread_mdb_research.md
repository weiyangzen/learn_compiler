# Research: sources/valgrind/none/tests/amd64-solaris/coredump_single_thread_mdb

## Purpose
Post-processes a Solaris Valgrind core dump with `mdb` to verify status, general-purpose registers, and stack trace in a deterministic form.

## Important APIs/Data Structures
The script invokes `/usr/bin/mdb vgcore.*` with debugger commands `::status`, `::regs`, and `::stack`. It uses Perl and `sed` filters to normalize variable file names, addresses, segment registers, frame pointer, flags, IDs, and platform-specific base registers.

## Control Flow
It prints a status section, pipes `::status` through normalizers, prints a registers section, filters `::regs`, then prints a stack-trace section using an inline Perl command to strip offsets from frame names.

## Dependencies
Depends on `/bin/sh`, `/usr/bin/mdb`, `perl`, `sed`, a `vgcore.*` file, and stable Solaris debugger command names.

## Integration Points
Used as a post-test check by `coredump_single_thread.vgtest` artifacts distributed from `amd64-solaris/Makefile.am`.

## Risks
Debugger output is highly version-sensitive. Glob `vgcore.*` assumes a single relevant core file. Over-filtering could hide meaningful register metadata, while under-filtering causes noisy diffs.

## Test/Build Signals
Expected output has `---Status---`, `---Registers---`, and `---Stack trace---` sections with normalized values. Missing cores or `mdb` failures produce visible command errors.
