# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/orrs-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orrs-diagnostics.s`
Purpose: diagnostic coverage for predicate `orrs`, enforcing `.b` predicate typing and zeroing-only behavior. Risk: small but necessary to keep flag-setting predicate logic distinct from plain `orrs` spelling mistakes.
