# Research: sources/nasm/travis/test/vmread.asm

## Purpose
This fixture validates VMREAD and VMWRITE operand-size rules in 32-bit and 64-bit modes.

## Important APIs/Data Structures
The source uses `bits 32` and `bits 64`, `vmread`, `vmwrite`, explicit `dword` and `qword` memory sizes, and inferred memory-size forms.

## Control Flow
The normal path assembles legal 32-bit dword and 64-bit qword forms, with inferred-size equivalents. The `ERROR` branch deliberately assembles qword memory in 32-bit mode and mismatched qword/dword combinations in 64-bit mode.

## Dependencies
It depends on VMX instruction definitions, operand-size inference, mode-sensitive register classes, and memory-size validation.

## Integration Points
The paired JSON runs a normal binary/stderr test and an expected-error stderr test.

## Risks
Incorrect inference could accept qword VMREAD to `eax` or dword VMREAD in 64-bit mode when the instruction form requires a mode-sized operand. Diagnostics are part of the expected output.

## Test/Build Signals
The success run should produce `vmread.bin` and `vmread.ok.stderr`; the error run should match `vmread.err.stderr`.
