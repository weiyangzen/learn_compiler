# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmlal-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmlal-diagnostics.s`
Purpose: negative validation for `pmlal`, one of the polynomial multiply-long forms gated by AES-related SVE features. Symbols/config: `RUN` uses `-mattr=+sve2p1,+sve-aes2`; checks tuple size/alignment, tuple element suffix `.q`, and source element width `.d`. Deps/integration: exercises matcher logic for combined feature requirements and tuple operands. Risks/study: demonstrates that this instruction is sensitive both to tuple cardinality and source width, not just mnemonic presence.
