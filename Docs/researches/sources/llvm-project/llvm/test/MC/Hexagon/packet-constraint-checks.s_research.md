# Research: sources/llvm-project/llvm/test/MC/Hexagon/packet-constraint-checks.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/packet-constraint-checks.s`
Focused negative suite for `HexagonMCChecker` packet legality diagnostics. Covered constraints are multiple writes to one register, writing read-only `PC`, and a new-value consumer without a producer; it depends on packet checker messaging rather than disassembly output. Risk is limited breadth, but the file is a compact map of fundamental packet invariants.
