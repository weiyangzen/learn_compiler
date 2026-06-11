# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/umaxqv-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/umaxqv-diagnostics.s`
Purpose: negative coverage for unsigned max reduction `umaxqv`. Symbols/config: same predicate, destination-class, and element-width rules as other `*qv` reduction diagnostics. Deps/integration: parser/type checks for unsigned reduction opcode family. Risks/study: should stay mechanically parallel with `uminqv` and signed variants.
