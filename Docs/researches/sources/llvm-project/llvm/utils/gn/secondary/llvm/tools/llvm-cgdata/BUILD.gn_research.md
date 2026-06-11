# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-cgdata/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-cgdata/BUILD.gn`
Purpose: builds `llvm-cgdata` via `driver_executable`. Key symbols: TableGen-generated `Opts`; deps on CGData, CodeGen, IR, Object, Option, Support; source `llvm-cgdata.cpp`. Integration: CLI around codegen data formats. Risks/study: codegen-data ecosystem is relatively isolated and centered on this tool/lib pair.
