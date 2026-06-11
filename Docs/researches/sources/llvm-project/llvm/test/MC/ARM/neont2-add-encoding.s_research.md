# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-add-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-add-encoding.s`
Thumb-2 NEON add-family regression set covering plain add, widening add (`vaddl`/`vaddw`), halving/rounding-halving add, saturating add, and narrowing high-half add (`vaddhn`/`vraddhn`). Important visible knobs are signedness, element width, `d`/`q` register class, and long/narrow result type transitions. This is a core arithmetic encoder test with broad ISA surface; study it as a map of how related arithmetic mnemonics reuse encoding structure.
