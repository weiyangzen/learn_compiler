# Research: sources/nasm/test/elftest.asm

## Purpose
ELF32 object-format assembly example with text/data/rodata/BSS-like symbols and a callable rotate routine. It is intended to link with `elftest.c`.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 32-bit; directives/pseudo-ops: `bits`, `global`, `extern`, `common`, `section`, `db`; instructions/macros invoked: `mov`, `push`, `ret`, `.label`, `loop`, `pop`, `greet`, `inc`, `call`, `add`; labels/symbols: `lrotate`; global declarations: `lrotate`, `greet`, `asmstr`, `textptr`, `selfptr`, `integer`; external declarations: `printf`; sections/segments: `.text`, `.data`, `.bss`, `.rodata`.

## Control Flow
The source emits straightforward assembly control flow: labels mark entry or local targets, branch/call/return instructions connect those blocks, and data or external symbols provide operands. NASM's relevant path is parse, symbol resolution, relocation selection, and backend emission rather than execution inside the test harness.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; related selected file(s): sources/nasm/test/elftest.c; source comments identify context: test source file for assembling to ELF, build with:, nasm -f elf elftest.asm.

## Integration Points
Integration points are symbol declarations integrate with object-file relocation/linkage checks.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 87; byte count: 2210; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
