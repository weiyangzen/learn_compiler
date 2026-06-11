# Research: sources/llvm-project/llvm/test/MC/Mips/set-oddspreg-nooddspreg-error.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-oddspreg-nooddspreg-error.s`
Negative test for odd single-precision FPU register policy with `-mattr=+nooddspreg`. It shows `.set oddspreg` can temporarily override the restriction, but `.set nooddspreg` restores diagnostics; risk area is incorrect precedence between target attributes and local state.
