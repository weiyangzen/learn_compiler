# Research: sources/llvm-project/llvm/test/MC/ARM/armv8.6a-matmul.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8.6a-matmul.s`
Purpose: positive ARM/Thumb coverage for i8mm instructions, with negative runs on v8.5A targets. Important config: `-mattr=+i8mm`, matrix multiply ops plus vector/scalar-lane `vusdot`/`vsudot`; integration role: encoding and feature gating for the Armv8.6-A matmul extension; study note: pairs naturally with the error file to understand accepted register shapes.
