# Research: sources/yasm/modules/arch/x86/tests/gen-fma-test.py

## Purpose
This Python script emits NASM-style FMA instruction cases. It exists to mechanically generate the cross product of FMA opcodes, suffixes, operand widths, operand orders, and register/register-or-memory operand forms.

## Important APIs/Data Structures
The main functions are `emit(opcode, suffix, width, order, optype)` and `gen(opcodes, combos, optypes, orders)`. The data sets are `orders`, `all_combos`, `packed_combos`, `opcodes1`, `opcodes2`, and `optypes`.

## Control Flow
The script prints `[bits 64]`, then iterates opcode groups through suffix/width combinations, FMA operand-order encodings `132`, `231`, and `213`, and operand types `rrr`/`rrm`. `emit` chooses XMM or YMM operands and memory widths before printing each generated instruction.

## Dependencies
The script depends only on the Python runtime and on Yasm accepting the emitted assembly syntax. It uses Python 2 style `print` statements, so running it under Python 3 without conversion will fail.

## Integration Points
The generator supports the checked-in FMA assembly coverage by making broad instruction tables reproducible. It is listed in the x86 test distribution so maintainers can regenerate or audit the FMA cases.

## Risks
The generated matrix can go stale if new FMA variants are added or operand restrictions change. Python-version drift is a practical risk because the file uses Python 2 syntax.

## Test/Build Signals
A useful signal is that the generated assembly assembles under the x86 64-bit test harness and matches the expected FMA bytes. Regeneration should produce deterministic instruction order.
