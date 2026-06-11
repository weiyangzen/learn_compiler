# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sopc-err.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopc-err.s`
- Purpose: Negative parser/validator tests for `SOPC` compare-related syntax, especially `s_set_gpr_idx_on` and literal-operand uniqueness.
- Important symbols/config: `gpr_idx(...)` mini-syntax is tested for malformed modes, duplicates, missing punctuation, and non-absolute expressions; compare instructions reject two distinct literal operands.
- Dependencies: `llvm-mc` expression parser, operand validator, and `FileCheck` error matching; target fixed to `tonga` (`VI`) because `s_set_gpr_idx_on` is VI-only.
- Integration role: Ensures assembler diagnostics stay precise for custom AMDGPU operand grammars, not just generic parse failures.
- Risks: Parser refactors could accidentally accept invalid mode lists or degrade message quality; unique-literal constraint is easy to break when normalizing immediates.
- Study notes: This file is mostly about front-end operand parsing, not encoding.
