# Research: sources/llvm-project/llvm/test/MC/VE/VFMAX.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VFMAX.s`
Vector FP reduction-like first/last element max/min ops `vfrmax.*` / `vfrmin.*` across `.d/.s`, `.fst/.lst`, and optional masks. Role is pinning reduction-direction and precision bits in a compact family. Risk is moderate because many variants differ by small opcode changes.
