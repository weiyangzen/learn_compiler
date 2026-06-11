# Research: sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-aliases.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/mftr-mttr-aliases.s`
- Purpose/coverage: positive alias lowering suite mapping many user-facing MT aliases (`mftc0`, `mftgpr`, `mftlo`, `mfthi`, `mftacx`, `mftdsp`, `mftc1`, `mfthc1`, `cftc1`, and `mtt*` counterparts) to canonical `mftr`/`mttr` encodings.
- Notes: This is the key reference for selector/register-field mapping inside MT transfer aliases. It is especially useful because the checked printed form shows the exact normalized `mftr`/`mttr` operand tuple.
