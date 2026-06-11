# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Target/X86/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Target/X86/BUILD.gn`
Builds `X86Tests` with analysis, asm parsing, codegen, MIR parser, IR/MC, passes, target libs, internal `X86GenSDNodeInfo`, and `InstCombine`. Role is X86 target-internal test coverage. Risk/study: mixes target internals with transform deps, widening failure causes.
