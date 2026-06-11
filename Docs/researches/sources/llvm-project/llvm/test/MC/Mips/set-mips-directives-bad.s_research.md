# Research: sources/llvm-project/llvm/test/MC/Mips/set-mips-directives-bad.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-mips-directives-bad.s`
Negative counterpart for `.set mips*` ISA directives under a baseline `-mcpu=mips1`. Each subsequent `.set` enables parsing of the directive itself but not unsupported instruction features relative to the active target, so instructions like `ll`, `dadd`, `rotr`, `mod`, `drotr32` must fail; this guards against `.set` over-permissively bypassing feature checks.
