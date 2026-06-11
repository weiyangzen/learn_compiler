# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/IR/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/IR/BUILD.gn`
Builds `IRTests` with `Analysis`, `AsmParser`, `IR`, `Passes`, `Support`, `Testing/Support`, and transform utils. The source list is broad and makes this the main IR semantics test binary. Risk/study: because it mixes core IR and pass-manager tests, failures may cross subsystem boundaries.
