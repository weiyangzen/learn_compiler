# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ptrue-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ptrue-diagnostics.s`
Purpose: negative coverage for SVE2.1 `ptrue` on predicate-as-counter registers. Symbols/config: rejects `pn7` and missing element suffix, explicitly requiring `pn8..pn15` plus width. Deps/integration: validates specialized `PN` register class handling in the assembler. Risks/study: short file, but important because plain SVE `ptrue pN.<t>` has different operand rules.
