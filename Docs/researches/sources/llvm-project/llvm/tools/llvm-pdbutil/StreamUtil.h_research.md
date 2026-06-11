# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/StreamUtil.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/StreamUtil.h`
Defines the stream-classification data model. `StreamPurpose` enumerates known roles, while `StreamInfo` stores stream index, short name, optional module index, and derived `getLongName()` formatting for named/module streams. Integration is downstream reporting code that needs stable human-readable stream labels without understanding native PDB layout internals.
