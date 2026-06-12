# Research: sources/nasm/test/segerr.asm

## Purpose
Negative test for invalid or questionable segment override prefixes in 64-bit mode, ending with %fatal to force a diagnostic path.

## Important APIs/Data Structures
Uses BITS 64, segment prefix syntax on arithmetic and branches, FS memory reference, labels, HLT/UDB, and %fatal.

## Control Flow
The assembler parses several prefixed instructions, reaches labels, then the preprocessor fatal directive terminates assembly.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Multiple errors may be emitted before %fatal; pass ordering can affect which diagnostic is observed first.

## Test/Build Signals
Expected test signal is failure diagnostics rather than object output.
