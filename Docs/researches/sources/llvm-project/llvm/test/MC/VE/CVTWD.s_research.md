# Research: sources/llvm-project/llvm/test/MC/VE/CVTWD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/CVTWD.s`
Broader conversion test for `cvt.w.d.{sx,zx}` plus rounding-mode suffixes. Important symbols are the variant mnemonics and `%s63`; dependencies are rounding-mode and signedness opcode selectors. Integration role is locking down one of the denser scalar-conversion encodings. Risk: many encodings differ only by high-bit modifiers, so this file catches bitfield regressions well.
