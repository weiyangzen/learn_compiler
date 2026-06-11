# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-objcopy/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-objcopy/BUILD.gn`
Purpose: builds `llvm-objcopy` and multiple tool aliases (`llvm-strip`, `llvm-bitcode-strip`, `llvm-install-name-tool`, `llvm-extract-bundle-entry`, plus optional GNU/cctools names). Key symbols: several distinct TableGen option sets, symlink loop/group, driver executable. Dependencies: MC, ObjCopy, Object, Option, Support, TargetParser. Integration: one binary multiplexes many object-manipulation personalities via argv0/options. Risks/study: alias/symlink behavior is core product behavior, not just packaging.
