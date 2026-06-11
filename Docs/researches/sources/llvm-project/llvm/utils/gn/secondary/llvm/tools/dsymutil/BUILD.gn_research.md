# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/dsymutil/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/dsymutil/BUILD.gn`
Purpose: builds `dsymutil` via `driver_executable`. Key symbols: TableGen-generated `Options`; deps on DWARF linker base/classic/parallel, AsmPrinter, target libs; sources cover debug-map parsing, Mach-O helpers, reproducer, Swift module support, and main driver. Integration: macOS debug symbol packaging tool; adds `CoreFoundation.framework` on macOS. Risks/study: both classic and parallel DWARF linker backends are linked in.
