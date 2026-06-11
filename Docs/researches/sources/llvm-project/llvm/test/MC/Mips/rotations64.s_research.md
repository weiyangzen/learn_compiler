# Research: sources/llvm-project/llvm/test/MC/Mips/rotations64.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/rotations64.s`
64-bit counterpart to the rotation tests, covering both 32-bit-width rotates and 64-bit-width `drol`/`dror` with many immediates, including wraparound cases like `64`, `65`, `95`, `127`. It validates how immediate normalization maps to `dsll/dsrl/dsll32/dsrl32` sequences or to `drotr/drotr32` on R2+; risks are off-by-one errors in rotate amount folding and wrong choice between `drotr` and `drotr32`.
