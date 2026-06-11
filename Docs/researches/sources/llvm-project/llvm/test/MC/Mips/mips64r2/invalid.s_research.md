# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r2/invalid.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/invalid.s`
Purpose: assembler semantic-negative suite for `mips64r2`.
Important symbols/configuration: rejects bad unsigned immediates (`andi/ori/xori`, `cache/pref`), bad shift ranges, `jalr.hb` src/dst equality, and extensive `dext/dins` family positional/size constraints with specific messages like `size plus position are not in the range 33 .. 64`.
Dependencies/integration: targets operand validators and instruction-specific semantic rules added in r2.
Risks: many line/column-sensitive checks; changing validator wording will require bulk updates.
Study notes: this file documents the most detailed immediate-range contract in the subset.
