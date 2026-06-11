# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreCallingConv.td

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreCallingConv.td`
Defines XCore calling conventions in TableGen.

`RetCC_XCore` returns `i32` values in `R0`-`R3`, then spills excess return values to 4-byte aligned stack slots. `CC_XCore` promotes `i8/i16` arguments to `i32`, reserves `R11` for `nest`, uses `R0`-`R3` for the first four integer arguments, and spills remaining `i32` arguments to 4-byte aligned stack slots.

Integration role: drives generated calling-convention lowering consumed in `XCoreISelLowering.cpp`. Study note: only 32-bit integer-focused rules are visible here; aggregate/other-type behavior relies on generic legalization or byval handling elsewhere.
