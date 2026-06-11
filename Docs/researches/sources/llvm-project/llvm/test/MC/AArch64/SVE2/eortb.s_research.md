# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/eortb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eortb.s`
Purpose: positive encoding/disassembly coverage for `eortb` on all lane widths, mirroring `eorbt.s` but for the `eortb` opcode family. Dependencies are `llvm-mc`, `llvm-objdump`, and `FileCheck`, with acceptance under `+sve2`/`+sme` and explicit rejection otherwise. Integration role is to lock the assembled bytes such as `0x451f9420` and ensure disassembly falls back to `<unknown>` without SVE2; risk is backend opcode-table drift. Study note: compare against `eorbt.s`; the structure is identical and only the opcode field differs.
