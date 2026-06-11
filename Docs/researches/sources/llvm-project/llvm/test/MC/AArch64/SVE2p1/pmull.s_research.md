# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmull.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmull.s`
Purpose: positive encoding coverage for `pmull`. Symbols/config: same feature combinations as `pmlal.s`; three representative tuples verify low/high register values and opcode bytes. Deps/integration: asserts encoding, decode, feature-gated rejection, and unknown fallback. Risks/study: compare against `pmlal.s` to isolate opcode-bit differences.
