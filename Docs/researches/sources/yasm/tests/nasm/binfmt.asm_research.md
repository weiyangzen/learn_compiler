# Research: sources/yasm/tests/nasm/binfmt.asm

## Purpose
Flat-binary regression covering origin, section switching, labels, relocatable data, BSS reservations, globals/externs, and a large `times` fill.

## Important APIs/Data Structures
Important source-level constructs include directives `bits`, `org`, `section`, `global`, `extern`, `times`, labels `label`, `label2`, instruction/data mnemonics `je`, `dd`, `dw`, `shl`, `label`, `mov`, `resb`, `db`, `call`, `label2`, `resd`, `times`, externs `label3`, and globals `label2`. These are not callable APIs; they are the assembler input surface under test.

## Control Flow
Assembly proceeds linearly through 26 non-comment/nonblank source lines. The file changes assembler state through directives, defines symbols as it encounters labels or `equ` statements, emits instructions/data/reservations, and relies on later assembler passes to resolve forward references and size-sensitive expressions.

## Dependencies
Depends on Yasm's NASM parser, x86 architecture backend where instructions are present, expression evaluator, symbol table, section manager, selected object format, and the `out_test.sh` plus `test_hd` regression harness.

## Integration Points
Integrates as a fixture in the NASM test suite: the harness pipes this file to `./yasm`, captures diagnostics, converts object output to hex, and compares both against neighboring expected files.

## Risks
Compatibility risks center on NASM syntax edge cases, pass convergence, address-size or operand-size inference, relocation classification, and stable diagnostic wording. Changes outside this file can alter expected bytes or warnings even though the fixture itself is static.

## Test/Build Signals
Primary signal is a passing `out_test.sh` comparison for this case: expected assembler status, `.errwarn` diagnostics when present, and `.hex` output generated through `test_hd`.
