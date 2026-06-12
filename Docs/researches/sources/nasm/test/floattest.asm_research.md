# Research: sources/nasm/test/floattest.asm

## Purpose
ELF32 floating-point runtime example using x87 instructions and `printf`. It assembles data constants, calls C library code, and exits through an interrupt path.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `global`, `extern`, `section`; instructions/macros invoked: `fld`, `fadd`, `sub`, `fstp`, `push`, `call`, `add`, `mov`, `xor`, `int`; labels/symbols: `_start`; global declarations: `_start`; external declarations: `printf`; sections/segments: `.text`, `.data`.

## Control Flow
The source emits straightforward assembly control flow: labels mark entry or local targets, branch/call/return instructions connect those blocks, and data or external symbols provide operands. NASM's relevant path is parse, symbol resolution, relocation selection, and backend emission rather than execution inside the test harness.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `optimized` with `-Ox -felf -ofloattest.o` -> `stdout stderr floattest.o`; source comments identify context: Testname=optimized; Arguments=-Ox -felf -ofloattest.o; Files=stdout stderr float, nasm -O99 -f elf32 floattest.asm, ld -m elf_i386 -o floattest floattest.o -I/lib/ld-linux.so.2 -lc.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `elf`, `floattest.o`; symbol declarations integrate with object-file relocation/linkage checks.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes.

## Test/Build Signals
line count: 28; byte count: 448; test/build metadata: `optimized` with `-Ox -felf -ofloattest.o` -> `stdout stderr floattest.o`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
