# Research: sources/valgrind/none/tests/x86-solaris/coredump_single_thread_mdb

## Purpose
Normalizes mdb output for the Solaris/x86 single-thread coredump general-register test.

## Important APIs/Data Structures
Shell pipeline uses `/usr/bin/mdb`, mdb dcmds `::status`, `::regs`, `::stack`, plus `perl` and `sed` filters.

## Control Flow
The script prints status, register, and stack sections, redacts variable paths/addresses/segment register values, drops volatile fields, and normalizes stack frame names.

## Dependencies
Depends on mdb, Perl, sed, and a generated `vgcore.*` from the paired test.

## Integration Points
It is the post-test comparator for `coredump_single_thread.c`.

## Risks
Changes in mdb formatting or multiple core files can destabilize output. It intentionally hides `%ebp`, `%eflags`, id, and status lines.

## Test/Build Signals
Expected signal is deterministic text sections suitable for `.post.exp` comparison.
