# Research: sources/llvm-project/llvm/test/MC/COFF/seh-unwindv2.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/seh-unwindv2.s`
Purpose: extensive coverage of SEH unwind version 2 epilog encoding, split chaining, and exception-handler data. Important directives are `.seh_unwindversion 2`, `.seh_unwindv2start`, `.seh_splitchained`, `.seh_handlerdata`, and multiple control-flow shapes; integration is new unwind-v2 encoding in `.xdata/.pdata`, with high regression risk around epilog offset collection, atend detection, chained secondary runtime functions, and coexistence with handler metadata.
