# Research: sources/nasm/misc/hints.txt

## Purpose
Historical note explaining Pentium 4 branch hint prefixes in NASM syntax. It documents that `2e` and `3e` are segment override prefixes usable as branch prediction hints.

## Important APIs/Data Structures
No executable APIs or data structures. The important content is the mapping from not-taken hint to `cs` and taken hint to `ds`.

## Control Flow
This is static text copied from a mailing-list response. It presents the question, answer, and suggested `%define` workaround for more descriptive names.

## Dependencies
Depends on assembler knowledge rather than code. It references NASM macro definitions as a possible user-level integration.

## Integration Points
Installed as miscellaneous NASM data by `misc/Makefile.in` if included in packaging. It can inform documentation or examples for branch hint syntax.

## Risks
The note is old and informal; modern processors may ignore or reinterpret branch hints. It should not be treated as current optimization guidance without architectural validation.

## Test/Build Signals
No build behavior. A syntax signal would be assembling `cs jnz label` and `ds jnz label` and checking emitted prefix bytes.
