# Research: sources/uclibc-ng/extra/scripts/gen-as-const.awk

## Purpose
This AWK script converts a list of C constant expressions into C code containing inline assembly markers, so a compiler assembly pass can reveal numeric constant values.

## Important APIs/Data Structures
Input lines are preprocessor directives, names, `NAME expression` pairs, or `--` separators. Output is a `dummy` function with `__asm__` statements embedding markers `@@@name@@@...@@@value@@@%0@@@end@@@`.

## Control Flow
Preprocessor directives pass through unchanged. The first non-directive starts function generation. Single-token lines are treated as `NAME NAME`. Separator lines are ignored. The `END` block closes the function if started.

## Dependencies
It depends on AWK and a later C compiler/assembler extraction step that recognizes the emitted marker format.

## Integration Points
Architecture build code can use this to generate headers of assembly constants from C structure offsets or macro values.

## Risks
Expressions are copied verbatim; syntax errors surface during C compilation. Marker extraction depends on compiler assembly output preserving the inline assembly string predictably.

## Test/Build Signals
A simple input such as `FOO 1+2` should generate compilable C with an inline assembly constraint using immediate value `((long) 1+2)`.
