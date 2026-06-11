# Research: sources/llvm-project/llvm/tools/llvm-lipo/CMakeLists.txt

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-lipo/CMakeLists.txt`
- Purpose: build recipe for `llvm-lipo`.
- Important symbols/config: links `${LLVM_TARGETS_TO_BUILD}`, `Object`, `Option`, `Support`, `TargetParser`, `TextAPI`, `Core`, `BinaryFormat`; tablegen source `LipoOpts.td`; optional `lipo` symlink.
- Dependencies: tablegen-generated parser defs via `LipoOpts.inc`; `GENERATE_DRIVER` support.
- Integration role: generates option parser tables and builds the Darwin `lipo` replacement.
- Risks: option-definition changes require synchronized tablegen reruns and source IDs.
- Study notes: `LLVM_INSTALL_CCTOOLS_SYMLINKS` is the compatibility hook for installing a `lipo` alias.
