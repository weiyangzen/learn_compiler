# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc-machine.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-machine.s`
Acceptance smoke test for `.machine` directive variants such as `push/pop`, quoted forms, `ppc64`, `altivec`, `power4`, `power8`. It currently only asserts syntax acceptance, which makes it useful as a parser compatibility test with toolchains like glibc.
