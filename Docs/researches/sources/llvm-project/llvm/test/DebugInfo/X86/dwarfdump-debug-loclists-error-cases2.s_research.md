# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loclists-error-cases2.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loclists-error-cases2.s`
Purpose: end-to-end counterpart to the legacy loc test, but for DWARFv5 loclists. A valid parameter `x0`, an out-of-range offset `x1`, and a truncated loclist `x2` are referenced from a v5 CU; expected output mixes correct rendering and targeted errors. Dependencies are v5 unit headers, `DW_FORM_sec_offset` location attributes, and loclists table decoding. Study note: useful for comparing legacy `.debug_loc` and v5 `.debug_loclists` behavior.
