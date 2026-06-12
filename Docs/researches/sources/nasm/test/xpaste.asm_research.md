# Research: sources/nasm/test/xpaste.asm

## Purpose
Case-insensitive token-paste regression for sizeof-style macros that concatenate a parameter with _size.

## Important APIs/Data Structures
%iassign OWORD_size, %idefine sizeof(_x_) _x_%+_size, and MOVDQA memory operand through ptr macro.

## Control Flow
The ptr macro expands eax+sizeof(oword), which must paste oword with _size and find OWORD_size case-insensitively.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Token-paste case folding and macro argument substitution can break computed address expressions.

## Test/Build Signals
Successful assembly of movdqa [ptr],xmm1 is the signal.
