# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/version-min-diagnostics.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/version-min-diagnostics.s`
Purpose: negative parser/range test for legacy `.ios_version_min`, `.macosx_version_min`, `.tvos_version_min`, and `.watchos_version_min`. It exhaustively checks invalid major/minor/update values and caret placement. Study note: this file is the legacy counterpart to the newer `.build_version` diagnostic tests.
