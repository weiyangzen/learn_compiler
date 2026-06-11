# Research: sources/llvm-project/llvm/test/MC/ARM/coprocessors.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/coprocessors.s`
- Purpose: matrix test for which coprocessor numbers are accepted on different ARM/Thumb architectures.
- Important symbols/config: compares `armv7`, `thumbv7`, `armv8`, `thumbv8`, and `thumbv8.1m.main`; probes `mrc` with `p0` through `p15`; prefixes partition accepted ranges `01234567CD`, `89`, `AB`, `EF`.
- Dependencies/integration: codifies architectural coprocessor namespace rules in the ARM parser.
- Risks/study notes: acceptance changes across architecture families are the whole point; this is a good lookup table when feature-gating coprocessor operands.
