# Research: sources/llvm-project/llvm/unittests/DebugInfo/DWARF/DWARFExpressionCopyBytesTest.cpp

Source group: `group-007237-4c3f167d4762`
Grouped report: `Docs/researches/groups/group-007237-4c3f167d4762_research.md`

## `sources/llvm-project/llvm/unittests/DebugInfo/DWARF/DWARFExpressionCopyBytesTest.cpp`
- Purpose: ensures raw `DWARFExpression` bytes can be extracted from parsed CFI and re-emitted byte-for-byte through the MC layer, which is important for binary rewriting/copying tools.
- Important symbols: `createStreamer` builds the MC object emission stack; `emitObjFile` emits a tiny relocatable object with `DW_CFA_def_cfa_expression` encoded via `emitCFIEscape`; `parseCFIsAndCheckExpression` reopens `.eh_frame`, finds the first FDE instruction with an expression operand, and compares `DWARFExpression::getData()` against the original bytes; `testExpr` drives the round-trip.
- Dependencies/configuration: x86_64 target MC components, `DWARFDebugFrame`, `DWARFContext`, ELF object parsing, and `createBinary`.
- Integration role: this is ABI/binary-tooling coverage rather than pretty-print coverage. It verifies preservation of uninterpreted expression bytes across parse/emit boundaries.
- Risks/study notes: target availability gates the suite; it checks the first matching `DW_CFA_def_cfa_expression` only, so it is intentionally focused on byte preservation rather than full frame-program semantics.
