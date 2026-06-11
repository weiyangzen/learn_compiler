# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Analysis/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Analysis/BUILD.gn`
Builds `AnalysisTests` with `Analysis`, parser/IR/pass/plugin libs, transform utils, and optional plugin modules on non-Windows. Non-mac/non-win also exports executable symbols via `-rdynamic`. Risk/study: runtime plugin tests depend on OS gating and can leave stale executables after reconfiguration, as the comments warn.
