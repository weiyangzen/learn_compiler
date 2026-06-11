# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVsimd.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVsimd.s`
- Purpose: exhaustive MC/disassembler coverage for the `+xcvsimd` CORE-V SIMD ALU extension on `riscv32`, checking textual assembly, emitted encodings, objdump round-trips, and extension-gated diagnostics.
- Important symbols/config: `RUN` lines exercise `llvm-mc`, `llvm-objdump`, `FileCheck`, `-show-encoding`, `-M no-aliases`, and a negative path without `+xcvsimd`. `CHECK-INSTR`, `CHECK-ENCODING`, and `CHECK-NO-EXT` partition behavior.
- Visible instruction families: packed arithmetic (`cv.add/sub/avg/min/max` and unsigned variants), shifts/logical ops, dot-product forms, extract/insert/shuffle/pack, comparisons, complex multiply/conjugate/subrotmj, and scaled/divided variants. Most families are tested across `.h`/`.b`, register/register, `sc`, and immediate `sci` forms, with representative register tuples and boundary-ish immediates like `-32`, `-1`, `32`, `63`.
- Integration role: this is a spec lock for the RISC-V MC layer’s opcode table, operand decoding, pretty-printing, and feature predicates for a vendor extension.
- Risks/study notes: the file is heavily pattern-generated; the main risk is silent copy/paste drift between mnemonic, encoding byte, and expected diagnostic. It is strong on breadth but light on semantic constraints beyond assembly acceptance and exact bit patterns.
