# Research: sources/llvm-project/llvm/tools/llvm-extract/CMakeLists.txt

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-extract/CMakeLists.txt`
- Purpose: build script for the `llvm-extract` tool.
- Important configuration: links `Analysis`, `BitWriter`, `Core`, `IPO`, `IRReader`, `IRPrinter`, `Passes`, and `Support`; builds a single-tool executable from `llvm-extract.cpp`.
- Dependencies: generated `intrinsics_gen`.
- Integration role: defines the standalone extraction utility in the LLVM tools tree.
- Study notes: linkage emphasizes IPO and pass pipeline support rather than MC/codegen components.
