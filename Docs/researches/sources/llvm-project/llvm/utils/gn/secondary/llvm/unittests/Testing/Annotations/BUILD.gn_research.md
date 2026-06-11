# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Testing/Annotations/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Testing/Annotations/BUILD.gn`
Builds a target also named `TestingSupportTests`, but against `Support` and `Testing/Annotations`. Role is annotations-helper tests. Risk/study: target-name duplication with `Testing/Support` is label-path-safe in GN but easy for humans to confuse.
