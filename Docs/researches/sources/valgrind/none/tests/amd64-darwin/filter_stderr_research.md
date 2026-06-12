# Research: sources/valgrind/none/tests/amd64-darwin/filter_stderr

## Purpose
Normalizes AMD64 Darwin stderr output for regression comparisons.

## Important APIs/Data Structures
The filter is a shell pipeline with two Perl passes: one removes Valgrind-style pid prefixes `==pid==`, `--pid--`, and `**pid**`; the other replaces hexadecimal addresses with `0x........`.

## Control Flow
The script reads stdin, strips variable pid decorations, normalizes addresses, and writes the filtered stream to stdout. It deliberately does not remove lines that start with `--`.

## Dependencies
Requires `/bin/sh`, `dirname`, and `perl`.

## Integration Points
Distributed by `amd64-darwin/Makefile.am` and used by Darwin `.vgtest` cases to stabilize output from Valgrind and child processes.

## Risks
Address normalization may mask address-specific diagnostics if such detail becomes relevant. The preserved `--` behavior is required by tests that rely on those lines.

## Test/Build Signals
A good run produces deterministic stderr diffs despite changing PIDs and addresses. Unexpected unfiltered paths or new variable tokens will appear as regression noise.
