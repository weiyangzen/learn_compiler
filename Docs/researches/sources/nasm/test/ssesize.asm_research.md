# Research: sources/nasm/test/ssesize.asm

## Purpose
SSE operand-size inference regression for MOVD, MOVDQA, and CMPPD with implicit versus explicit memory/immediate sizes.

## Important APIs/Data Structures
Uses MOVD, MOVDQA, CMPPD, explicit dword/oword/byte qualifiers, section .bss, and reso.

## Control Flow
Assembles code references to foo, then declares foo in .bss as one octoword reservation.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Memory size inference for SSE instructions can produce ambiguous or incorrectly sized encodings.

## Test/Build Signals
Successful assembly and stable diagnostics are the expected signal.
