# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-libtool-darwin/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-libtool-darwin/BUILD.gn`
Purpose: builds `llvm-libtool-darwin` plus optional `libtool` alias. Key symbols: TableGen `Opts`, symlink group, `driver_executable`. Dependencies: Object, Option, Support, TargetsToBuild, TargetParser. Integration: Darwin cctools-compatible frontend. Risks/study: alias generation depends on `llvm_install_cctools_symlinks`.
