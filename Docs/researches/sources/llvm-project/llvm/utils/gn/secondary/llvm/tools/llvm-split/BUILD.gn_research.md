# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-split/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-split/BUILD.gn`
Defines `llvm-split` with IR reading/writing, codegen, MC, target parsers, and IPO/Utils transforms. Integration role is IR/module splitting with broad backend awareness. Risk/study: all-target parser/codegen deps increase build cost and couple the tool to target registry setup.
