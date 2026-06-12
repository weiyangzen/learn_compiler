# Research: sources/nasm/test/vpcmp.asm

## Purpose
AVX-512 VPCMP alias and immediate-form regression for byte/word/dword/qword comparisons with mask registers.

## Important APIs/Data Structures
Uses vpcmpeq*, vpcmpgt*, vpcmpneq*, vpcmple*, generic vpcmp[bw dq] with immediates, k mask operands, zmm registers, and write masks.

## Control Flow
Straight-line aliases are grouped by comparison predicate and element width.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Alias-to-immediate mapping and mask operand parsing can drift when instruction tables are updated.

## Test/Build Signals
Successful assembly and stable bytes are expected.
