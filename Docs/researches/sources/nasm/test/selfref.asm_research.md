# Research: sources/nasm/test/selfref.asm

## Purpose
Preprocessor self-reference regression for %? and %*? expansion inside idefine and imacro definitions.

## Important APIs/Data Structures
Uses %idefine, %imacro/%endmacro, case-insensitive macro names, automatic macro-name tokens %? and %*?, and MOV operands using generated symbols.

## Control Flow
Top-level definitions capture macro names, then Foo1 and Foo2 expand and create Bar/baz symbols used by later MOV instructions.

## Dependencies
Depends on NASM preprocessor macro identity tracking and symbol generation, not on external files.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Self-referential macro names are sensitive to case folding and expansion timing.

## Test/Build Signals
Successful assembly demonstrates that macro identity expansions remain resolvable.
