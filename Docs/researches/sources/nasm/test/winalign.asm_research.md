# Research: sources/nasm/test/winalign.asm

## Purpose
Windows object section alignment regression for rdata-style sections, repeated section declarations, and sectalign.

## Important APIs/Data Structures
Uses SECTION with attributes rdata and align=N, custom section names, DD data, and SECTALIGN.

## Control Flow
Defines multiple sections, reopens ultra/infra/omega with changed alignment attributes, and emits data in each.

## Dependencies
Depends on win32/win64 object backend section attribute handling when run in that context.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Reopening sections with conflicting attributes can lose or override alignment unexpectedly.

## Test/Build Signals
Object output should preserve section flags and alignments consistently.
