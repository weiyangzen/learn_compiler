# Research: sources/llvm-project/llvm/test/MC/VE/CVTLD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/CVTLD.s`
Covers `cvt.l.d` and rounding-mode suffixes `rz/rp/rm/rn/ra`, using both immediates and `%s63`. Dependencies are rounding-mode parser tables and opcode mode bits; role is pinning canonical spelling and field placement for long-from-double conversions. Risk: suffix aliasing is brittle because many variants only differ by one embedded mode constant.
