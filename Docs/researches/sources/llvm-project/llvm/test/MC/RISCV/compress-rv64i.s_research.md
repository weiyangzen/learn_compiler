# Research: sources/llvm-project/llvm/test/MC/RISCV/compress-rv64i.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/compress-rv64i.s`
Purpose: MC regression for RV64-only compressed `C` forms, checking assembler aliases, canonical no-alias spellings, emitted bytes, and round-trip disassembly.

Important symbols/configuration: uses `llvm-mc -triple riscv64 -mattr=+c`, with both default alias printing and `-M no-aliases`; exercises `c.ld`, `c.sd`, `c.addiw`, `c.subw`, `c.addw`, `c.ldsp`, `c.sdsp` via ordinary mnemonics like `ld`, `sd`, `addiw`, `subw`, `addw`.

Dependencies/integration: depends on `llvm-mc`, `llvm-objdump`, and `FileCheck`; sits in the RISCV MC test suite to validate encoding selection and disassembler rendering for compressed RV64I-only instructions.

Risks: two alias checks are effectively missing because `CHEACK-ALIAS` is misspelled on the `addiw` and `subw` cases, so those alias expectations are not enforced. The duplicated `addw` coverage also implicitly tests operand canonicalization (`addw s0, a5, s0` compressing to `c.addw s0, a5`).

Study notes: useful for seeing which uncompressed spellings the assembler is expected to fold into compressed encodings, and how stack-pointer forms (`ld/sp`, `sd/sp`) are distinguished from generic base-register forms.
