# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sdot-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sdot-diagnostics.s`
Purpose: negative validation for SVE2.1 `sdot` lane and full-vector forms on halfword sources accumulating to signed word destinations. Symbols/config: checks lane range `[0,3]`, illegal destination/source widths, and repeats failures after `movprfx` to guard prefix-path validation. Deps/integration: exercises matcher paths that interact with `movprfx`-compatible instructions. Risks/study: the duplicated `movprfx` cases help catch bugs where prefixed forms skip normal operand validation.
