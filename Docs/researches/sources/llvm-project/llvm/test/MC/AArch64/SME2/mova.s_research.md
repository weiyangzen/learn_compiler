# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/mova.s

Source group: `group-006719-6f8b15de8ebf`
Grouped report: `Docs/researches/groups/group-006719-6f8b15de8ebf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/mova.s`
- Purpose: large conformance matrix for valid SME2 `mova` plus alias `mov`, covering assembly, disassembly, object emission, unknown-instruction fallback without SME2, and encoding round-trip.
- Important symbols/configuration: multiple `RUN` lines invoke `llvm-mc`, `llvm-objdump`, `sed`, and `FileCheck` with `CHECK-ENCODING`, `CHECK-INST`, `CHECK-ERROR`, and `CHECK-UNKNOWN`; every case embeds the expected 32-bit bit pattern as a comment and the byte encoding in `CHECK-ENCODING`.
- Dependencies: AArch64 SME2 instruction definitions for ZA horizontal/vertical slices (`za0h`, `za1v`, etc.), bare `za.d[wN, imm, vgx2/vgx4]`, element widths `.b/.h/.s/.d`, 2-register and 4-register vector lists, and canonicalization of `mova` to printed `mov`.
- Integration role: this is effectively the executable spec for the assembler/disassembler surface of SME2 move-between-ZA-and-Z-register operations, including both directions, alias handling, omitted default VG syntax, and slice/index encoding coverage across representative registers and offsets.
- Risks: the file is exhaustive but mechanically repetitive, so review/maintenance errors are easy; one wrong byte or canonical spelling breaks a test far from the semantic bug. It also relies on exact disassembler pretty-printing, not just opcode acceptance.
- Study notes: read it by families rather than linearly: 2-vector slice moves, 4-vector slice moves, bare `za.d[...]` forms with `vgx2` and `vgx4`, then the reverse direction. The comments let you infer which opcode bits encode width, ZA orientation, direction, vector-count, and slice/index fields.
