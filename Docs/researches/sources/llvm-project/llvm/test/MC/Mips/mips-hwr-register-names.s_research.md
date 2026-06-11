# Research: sources/llvm-project/llvm/test/MC/Mips/mips-hwr-register-names.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-hwr-register-names.s`
- Purpose/coverage: verifies `rdhwr` accepts both symbolic hardware register names (`$hwr_cpunum`, `$hwr_synci_step`, `$hwr_ulr`, etc.) and raw numeric forms under `mips32r2`.
- Integration/risk/study notes: checks the printer surrounds `rdhwr` with `.set push/.set mips32r2/.set pop`, reflecting ISA gating in emitted assembly; study note is the visible FIXME that this still depends on printer behavior rather than codegen-produced `.set` directives.
