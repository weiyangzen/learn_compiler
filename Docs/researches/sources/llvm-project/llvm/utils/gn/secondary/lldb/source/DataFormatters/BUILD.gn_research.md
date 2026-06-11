# Research: sources/llvm-project/llvm/utils/gn/secondary/lldb/source/DataFormatters/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lldb/source/DataFormatters/BUILD.gn`
Builds LLDB’s data formatter subsystem. Its deps show it relies on Core/Utility/ValueObject and intentionally omits Interpreter/Symbol/Target because of cycle issues; integration role is user-facing rendering of inspected values, and risk lies in those commented cycles plus its proximity to plugin/type logic.
