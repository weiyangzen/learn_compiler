# Research: sources/nasm/test/xdefine.asm

## Purpose
Preprocessor %xdefine regression for expansion-time capture versus later macro redefinition and concatenated macro names.

## Important APIs/Data Structures
%idefine, %define, %xdefine, expression macros, db data, and bracketed %[...] expansion in MNCURRENT.

## Control Flow
Defines helper macros, captures _1digits(8), captures ctr while n is 0x21, redefines n, then emits both captured and current values.

## Dependencies
Depends on NASM preprocessor expansion timing and token capture semantics.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Changing %xdefine to delay or over-eagerly expand tokens would alter emitted bytes.

## Test/Build Signals
Expected data bytes include documented 0x38, 0x21, and 0x22 behavior.
