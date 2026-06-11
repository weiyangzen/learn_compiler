# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1w-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1w-diagnostics.s`
Negative test for `st1w` diagnostics under `+sve`, structurally mirroring `st1h-diagnostics.s` but with word-sized constraints. Key checks are VL offset range `[-8,7]`, predicate restrictions, singleton list validation, scalar offset requirement `lsl #2`, scalar/vector shift expectations (`#2`), vector-immediate multiple-of-4 range `[0,124]`, and `movprfx` hazards; risk is high duplication across width variants, but that duplication makes width-specific diagnostics explicit.
