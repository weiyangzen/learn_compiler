# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop3-convert.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop3-convert.s`
- Purpose: Tests mnemonic alias conversion/canonicalization between generic spellings and concrete VOP1/VOP2 encodings, plus VI-only half-precision aliases.
- Important symbols/config: Many instructions are written without `_e32` but checked as concrete `e32` forms; also includes literal/immediate normalization and special-register sources.
- Dependencies: Alias-selection logic in the assembler, target-specific opcode tables.
- Integration role: Ensures user-facing shorthand mnemonics lower to the expected encoding family and print canonically.
- Risks: Alias policy changes can alter printed mnemonics without changing bytes; these tests will catch such front-end drift.
- Study notes: This file is about spelling conversion, not new instruction semantics.
