# Research: sources/nasm/test/vmread.asm

## Purpose
VMREAD/VMWRITE operand-size regression in 32- and 64-bit modes, including ERROR-gated invalid size combinations.

## Important APIs/Data Structures
Uses BITS 32/64, vmread/vmwrite, explicit dword/qword memory qualifiers, implicit memory qualifiers, eax/rax.

## Control Flow
Valid groups are assembled first; ERROR block then attempts invalid operand-size combinations.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Implicit memory size inference differs by mode and can accidentally accept invalid forms.

## Test/Build Signals
Normal metadata assembles to flat binary; ERROR builds should produce expected diagnostics.
