# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-at.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-at.s`
- Purpose: verifies `AT S1E1RP/S1E1WP` translation instructions and their `pan-rwv` feature gating.
- Important symbols/configuration: accepted under `+v8.2a`, `-v8.2a,+pan-rwv`, and `+v8r`; rejected when `pan-rwv` is absent.
- Dependencies: feature implication logic between architecture levels and explicit `pan-rwv`; assembler must print “requires: pan-rwv”.
- Integration role: regression test for feature decomposition, ensuring `AT` sub-opcodes are not enabled by generic baseline alone.
- Risks: small file but high value for feature-gating regressions, especially if architecture bundles change.
- Study notes: both instructions share the same diagnostic style and differ only in op encoding and mnemonic suffix.
