# Research: sources/nasm/test/testdos.asm

## Purpose
Historical DOS 16-bit flat-binary regression for a Borland-built NASM miscompile involving absolute memory load and far jump.

## Important APIs/Data Structures
Uses ORG 0100h, MOV ax,[3], and JMP 0FFFFh:0000.

## Control Flow
Emits two DOS-style instructions at origin 0x100; comments document expected hex bytes.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
16-bit absolute-address encoding and far pointer ordering must remain stable.

## Test/Build Signals
Flat binary testdos.bin should match expected bytes with clean stdout/stderr.
