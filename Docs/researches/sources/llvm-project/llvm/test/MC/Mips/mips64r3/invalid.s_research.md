# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r3/invalid.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r3/invalid.s`
Purpose: semantic-negative tests for r3 assembler constraints.
Important symbols/configuration: rejects out-of-range `cache/pref`, `drotr32`, invalid `jalr.hb` source/destination equality, and invalid register number `$32` in `sd`.
Dependencies/integration: operand validation for instructions still present in r3.
Risks: coverage is thin compared with r2/r5; only a few representative errors.
Study notes: the `$32` case confirms register parsing/validation remains explicit in MC.
