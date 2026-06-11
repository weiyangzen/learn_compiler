# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-cfi-verify/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/tools/llvm-cfi-verify/BUILD.gn`
Defines `CFIVerifyTests` with symbolization, MC/parser/object/support, all-target asm/disassembler deps, and `llvm-cfi-verify/lib`, using a custom main. Role is tool-library unit testing with target decoding. Risk/study: all-target linkage and custom harness are the main integration factors.
