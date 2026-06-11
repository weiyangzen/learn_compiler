# Research: sources/llvm-project/llvm/test/MC/VE/VFIXX.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VFIXX.s`
Vector FP-to-long conversion `vcvt.l.d` with rounding modes and mask variants. Role is the long-width counterpart to `VFIX.s`. Risk is lower because no `.sx/.zx` split exists, but rounding-mode coverage remains important.
