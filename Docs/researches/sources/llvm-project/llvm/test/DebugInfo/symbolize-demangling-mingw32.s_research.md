# Research: sources/llvm-project/llvm/test/DebugInfo/symbolize-demangling-mingw32.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-demangling-mingw32.s`
Purpose: demangling coverage for MinGW32 symbol names and calling-convention decorations. It defines raw COFF-style symbol spellings for C, C++, stdcall, fastcall, vectorcall, and Rust, then checks `llvm-symbolizer` normalizes them to user-facing names and line locations. Integration role: exercises symbolizer’s demangler selection on Windows GNU ABI names rather than DWARF-heavy paths.
