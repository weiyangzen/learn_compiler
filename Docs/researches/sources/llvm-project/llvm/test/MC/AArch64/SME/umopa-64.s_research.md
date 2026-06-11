# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/umopa-64.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umopa-64.s`
Positive `umopa` test for `.d` destinations under `+sme-i16i64`. Legal destinations expand to `za0-za7.d` and sources become halfword Z registers; all other RUN-line behavior matches the family pattern. Integration role is extension-gated unsigned accumulation coverage.
