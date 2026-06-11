# Research: sources/llvm-project/llvm/test/MC/Mips/rotations32.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/rotations32.s`
Positive test for 32-bit rotate pseudos `rol`/`ror` on pre-R2 and R2+ CPUs. The important behavior is alias expansion: older ISAs expand into `negu`/shift/or sequences, while R2+ can use `rotr`/`rotrv`; study note is that pseudo lowering differs by ISA level even when the source mnemonic is identical.
