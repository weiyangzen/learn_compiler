# Research: sources/nasm/test/strlen.asm

## Purpose
Negative preprocessor test for %strlen with a missing macro argument.

## Important APIs/Data Structures
Defines strlen_test macro, calls %strlen len %2 even though the macro has one argument, then invokes strlen_test.

## Control Flow
Macro expansion immediately evaluates the invalid %2 reference and should produce a preprocessor diagnostic.

## Dependencies
Depends only on NASM macro argument validation.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Error wording and phase may change if macro arity checking changes.

## Test/Build Signals
Expected signal is an assembly/preprocessor failure, not binary output.
