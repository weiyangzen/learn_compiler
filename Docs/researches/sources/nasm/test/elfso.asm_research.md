# Research: sources/nasm/test/elfso.asm

## Purpose
ELF32 shared-library assembly example using PIC/GOT-style access, extern calls, common symbols, and exported functions. It validates object/link integration with a C harness.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 32-bit; directives/pseudo-ops: `bits`, `global`, `extern`, `common`, `section`, `db`; instructions/macros invoked: `mov`, `push`, `pop`, `ret`, `call`, `add`, `.label`, `loop`, `greet`, `inc`; labels/symbols: `lrotate`, `.getgot`; global declarations: `lrotate`, `greet`, `asmstr`, `textptr`, `selfptr`, `integer`; external declarations: `printf`, `_GLOBAL_OFFSET_TABLE_`; sections/segments: `.text`, `.data`, `.bss`.

## Control Flow
The source emits straightforward assembly control flow: labels mark entry or local targets, branch/call/return instructions connect those blocks, and data or external symbols provide operands. NASM's relevant path is parse, symbol resolution, relocation selection, and backend emission rather than execution inside the test harness.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `unoptimized` with `-O0 -felf -oelfso.o` -> `stdout stderr elfso.o`; `optimized` with `-Ox -felf -oelfso.o` -> `stdout stderr elfso.o`; related selected file(s): sources/nasm/test/elftest64.c; source comments identify context: Testname=unoptimized; Arguments=-O0 -felf -oelfso.o; Files=stdout stderr elfso.o, Testname=optimized;   Arguments=-Ox -felf -oelfso.o; Files=stdout stderr elfso.o, test source file for assembling to ELF shared library.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `elf`, `elfso.o`; symbol declarations integrate with object-file relocation/linkage checks.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 100; byte count: 2811; test/build metadata: `unoptimized` with `-O0 -felf -oelfso.o` -> `stdout stderr elfso.o`; `optimized` with `-Ox -felf -oelfso.o` -> `stdout stderr elfso.o`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
