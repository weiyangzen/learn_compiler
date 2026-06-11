# Research: sources/llvm-project/llvm/test/MC/Hexagon/v60-shift.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-shift.s`
HVX shift/count test covering per-lane variable shifts and count-like ops `vcl0`, `vnormamt`, `vpopcount`. It integrates as vector-lane shift/count encoding coverage for `vlsr`, `vasl`, `vasr`, `vror`, and count transforms. Risk is that type suffixes drive semantics heavily; track `.h/.w/.uh/.uw` distinctions.
