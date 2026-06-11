# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmlal.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmlal.s`
Purpose: positive encoding test for `pmlal`. Symbols/config: accepted under `+sve-aes2,+sve2p1` or `+sve-aes2,+ssve-aes`; tests 2-register `.q` destination tuples with `.d` sources. Deps/integration: checks opcode bytes, feature gating text, object/disassembly round-trip. Risks/study: notable because gating text references both SVE and `ssve-aes`, so feature interactions matter.
