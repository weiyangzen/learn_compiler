# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-mca/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-mca/BUILD.gn`
Builds `LLVMMCATests` with MC/MCA/Object/Support/TargetParser and conditionally adds X86 sources via a `source_set("X86")`; it also appends view sources from the production tool tree. Role is llvm-mca library/view testing. Risk/study: mixing local tests with production `Views/` sources makes ownership less obvious.
