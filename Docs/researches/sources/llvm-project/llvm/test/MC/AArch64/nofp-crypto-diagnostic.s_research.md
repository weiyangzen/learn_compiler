# Research: sources/llvm-project/llvm/test/MC/AArch64/nofp-crypto-diagnostic.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/nofp-crypto-diagnostic.s`
Purpose: verifies crypto-related instructions still reject correctly when FP is disabled, even if `+neon,+crypto` are enabled.
Important symbols/configuration: `-mattr=+neon,+crypto,-fp-armv8`; tested instruction is `sha1h s0, s1`.
Dependencies/integration: checks the feature dependency model for SHA instructions, specifically that `sha1h` reports `instruction requires: sha2`.
Risks/study notes: tiny but targeted; useful for catching accidental coupling/decoupling between crypto and FP/NEON feature predicates.
