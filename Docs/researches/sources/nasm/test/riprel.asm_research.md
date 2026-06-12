# Research: sources/nasm/test/riprel.asm

## Purpose
Large generated 64-bit addressing regression for RIP-relative versus absolute memory references. It covers default abs, default rel, segment overrides, explicit abs/rel, a32/a64 address-size qualifiers, dword/qword address-size decorations, register result widths, and immediate/symbol addresses.

## Important APIs/Data Structures
Defines macro dotest, label foo, DEFAULT mode directives, segment override forms es/fs/gs, and MOV memory operands across 8/16/32/64-bit destination registers.

## Control Flow
Two test metadata entries assemble the same source at -O0 and -Ox. Macro expansion creates an exhaustive instruction matrix, then NASM resolves each memory expression under the active default addressing policy.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
The file is intentionally repetitive and generated from riprel.pl; manual edits can desynchronize coverage from the generator. Encoding changes may be optimization-sensitive and can affect both binary output and warning streams.

## Test/Build Signals
Expected signals are stdout/stderr stability and riprel.bin byte identity for both unoptimized and optimized invocations.
