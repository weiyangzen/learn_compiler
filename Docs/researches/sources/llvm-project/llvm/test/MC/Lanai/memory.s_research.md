# Research: sources/llvm-project/llvm/test/MC/Lanai/memory.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Lanai/memory.s`
Large Lanai memory-instruction matrix covering RM, RRM, SPLS, SLS, and SLI forms with pre/post increment, scaled, absolute, signed/unsigned byte/halfword loads, and relocation-bearing `hi(...)` operands. Important outputs include both encodings and `MCInst` operand dumps; integration role is comprehensive parser/encoder coverage for Lanai addressing modes. Risk is breadth and format brittleness; study by addressing-mode class headers already present in the file.
