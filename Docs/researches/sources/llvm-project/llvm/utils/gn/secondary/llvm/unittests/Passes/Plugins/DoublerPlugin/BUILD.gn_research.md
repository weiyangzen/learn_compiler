# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Passes/Plugins/DoublerPlugin/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/Passes/Plugins/DoublerPlugin/BUILD.gn`
Defines `DoublerPlugin` as a loadable module output next to its test, depending only on header targets and manual `-fPIC` where needed. Role is a minimal pass plugin fixture. Risk/study: header-only linkage keeps it tiny but makes API/include drift immediately visible.
