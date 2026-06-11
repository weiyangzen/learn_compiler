# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/smaxqv-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/smaxqv-diagnostics.s`
Purpose: negative test for signed max reduction `smaxqv`. Symbols/config: predicate restricted to `p0..p7`, destination must be `vN`, and source/destination element widths must match. Deps/integration: parser and type-check coverage for new reduction opcodes. Risks/study: closely parallels `orqv`/`sminqv`/`umaxqv`/`uminqv`, so changes should stay synchronized.
