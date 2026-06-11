# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/atomic.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/atomic.s`
- Purpose: raw input fixture for `A`-extension instruction spelling, focused on `Zalrsc` and `Zaamo`.
- Important symbols/configuration: covers `lr/sc` plus `amoswap/amoadd/amoxor/amoand/amoor/amomin/amomax/amominu/amomaxu` for `.w` and `.d`, each with plain, `.aq`, `.rl`, and `.aqrl` variants.
- Dependencies and integration: no RUN/CHECK block here; this reads as a reusable mnemonic catalog for downstream tests or generators that need valid atomic instruction samples.
- Risks and study notes: narrower `Zabha` forms and `Zacas` are absent here even though they appear in the generic-ooo test, so this fixture is intentionally partial.
