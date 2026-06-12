# Research: sources/nasm/test/sreg.asm

## Purpose
64-bit segment-register move regression covering moves into and out of ES/SS/DS/FS/GS/CS with register and memory operands of explicit and implicit sizes.

## Important APIs/Data Structures
Uses BITS 64, MOV segment-register forms, 16/32/64-bit general registers, memory operands, and explicit word/qword qualifiers.

## Control Flow
Straight-line matrix of segment-register transfers exercises operand selection and size checking.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Illegal CS writes and questionable qword memory qualifiers may affect diagnostics; duplicate FS eax case is part of fixture behavior.

## Test/Build Signals
Assembly diagnostics and exact encodings reveal segment-register operand regressions.
