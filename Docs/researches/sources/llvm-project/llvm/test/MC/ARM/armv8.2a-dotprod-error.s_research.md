# Research: sources/llvm-project/llvm/test/MC/ARM/armv8.2a-dotprod-error.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8.2a-dotprod-error.s`
Purpose: operand-validation test for dot-product indexed forms. Important symbols/config: bad lane index `[2]` and illegal `d16` source in scalar-lane Q forms; integration role: ensures matcher enforces lane range and low-register subset constraints; risk/study note: this is where architectural shape constraints are documented most clearly, not the positive file.
