# Research: sources/nasm/test/elf64so.asm

## Purpose
ELF64 shared-library assembly example with exported functions/data, GOT/relocation-sensitive addressing, common symbols, and C library calls. It pairs with the 64-bit C harness.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 64-bit; directives/pseudo-ops: `bits`, `global`, `extern`, `common`, `section`; instructions/macros invoked: `mov`, `lea`, `push`, `pop`, `xor`, `jmp`, `.label`, `loop`, `ret`, `cmp`; labels/symbols: `lrotate`, `greet_s`, `greet_m`, `.end`; global declarations: `lrotate`, `greet_s`, `greet_m`, `asmstr`, `textptr`, `selfptr`, `useless`, `integer`; external declarations: `printf`, `_GLOBAL_OFFSET_TABLE_`; sections/segments: `.text`, `.data`, `.bss`.

## Control Flow
The source emits straightforward assembly control flow: labels mark entry or local targets, branch/call/return instructions connect those blocks, and data or external symbols provide operands. NASM's relevant path is parse, symbol resolution, relocation selection, and backend emission rather than execution inside the test harness.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; related selected file(s): sources/nasm/test/elftest64.c; source comments identify context: test source file for assembling to ELF64 shared library, build with:, nasm -f elf64 elf64so.asm.

## Integration Points
Integration points are symbol declarations integrate with object-file relocation/linkage checks.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes.

## Test/Build Signals
line count: 118; byte count: 3459; test/build metadata: no embedded `Testname=` metadata; it is likely invoked by a broader test manifest, by inclusion from another fixture, or as an expected-error/parser-robustness case; successful signal is stable assembly acceptance or stable expected diagnostics when run by the surrounding NASM test harness.
