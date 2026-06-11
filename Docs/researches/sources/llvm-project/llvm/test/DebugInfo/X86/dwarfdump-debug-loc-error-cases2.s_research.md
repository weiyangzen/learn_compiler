# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loc-error-cases2.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loc-error-cases2.s`
Purpose: end-to-end `.debug_info` + `.debug_loc` test for good, out-of-bounds, and truncated `DW_AT_location` offsets on formal parameters `x0`, `x1`, and `x2`. `x0` points to a valid two-entry loclist, `x1` to `0xdeadbeef`, and `x2` to a list whose declared expr size overruns section end. Dependencies are DIE attribute decoding, sec-offset resolution, and location dump/error printing. Risk: validates that failures stay localized to the broken attribute instead of poisoning the whole CU dump.
