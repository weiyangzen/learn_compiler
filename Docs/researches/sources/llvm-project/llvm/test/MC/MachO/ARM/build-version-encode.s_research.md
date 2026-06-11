# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-encode.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-encode.s`
Purpose: verifies that `.build_version tvos,1,2,3` encodes into `LC_BUILD_VERSION` with platform `tvos` and version `1.2.3`. Dependencies are `llvm-mc` and `llvm-readobj --macho-version-min`. Integration role: basic positive-path encoding test for build-version load commands.
