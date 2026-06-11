# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyAsmPrinter.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyAsmPrinter.cpp`
- Purpose: main Wasm `AsmPrinter`, responsible for converting machine code into Wasm text/object emission plus Wasm-specific declarations and custom sections.
- Important logic: emits function/global/table/tag typing, `.functype`/`.local` declarations, Emscripten invoke-name remapping, producer and target-feature custom sections, annotation-based function-attribute custom sections, function signatures/locals, and per-instruction MC lowering while skipping pseudos like `ARGUMENT_*`, `COMPILER_FENCE`, and synthetic catch-clause markers.
- Integration/risk/study notes: depends on `WebAssemblyTargetStreamer`, `WebAssemblyMCInstLower`, `WebAssemblyFunctionInfo`, runtime libcall signatures, target info, and type utilities; symbol typing here must match relocation logic in the object writer; visible TODO: wasm-var globals with initializers do not actually emit initializer contents yet.
