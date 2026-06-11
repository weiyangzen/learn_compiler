# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmull-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmull-diagnostics.s`
Purpose: negative validation for `pmull`. Symbols/config: mirrors `pmlal-diagnostics` but for multiply without accumulation; requires `+sve2p1,+sve-aes2`, `.q` destination tuple, `.d` sources, and aligned 2-register tuple. Deps/integration: parser/type-checking regression coverage. Risks/study: useful paired study with `pmlal` because only opcode semantics differ; operand constraints are the same.
