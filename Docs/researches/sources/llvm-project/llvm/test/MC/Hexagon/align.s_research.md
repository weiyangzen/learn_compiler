# Research: sources/llvm-project/llvm/test/MC/Hexagon/align.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/align.s`
Purpose: broad Hexagon alignment test for packet-sized NOP padding, `.align`, `.p2align`, `.falign`, packet boundaries, labels, and non-paddable solo instructions. Integration role is assembler layout plus packet filler generation; study note is the “don’t search backwards across labels” rule.
