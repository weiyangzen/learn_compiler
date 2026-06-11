# Research: sources/llvm-project/llvm/test/MC/WebAssembly/objdump.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/objdump.s`
Purpose: checks `llvm-objdump -d` pretty-printing of Wasm locals and instructions. Important symbols are `test0` and `test1`; the file verifies local declarations (`f32, f64, v128, v128` and `i32, i64, funcref`) appear in disassembly ahead of byte offsets/opcodes. Risk: disassembler formatting and section offsets must remain stable. Study note: useful when tracing how MC-local groups are rendered back by `llvm-objdump`.
