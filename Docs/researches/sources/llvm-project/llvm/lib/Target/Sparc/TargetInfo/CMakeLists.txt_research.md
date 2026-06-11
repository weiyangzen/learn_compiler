# Research: sources/llvm-project/llvm/lib/Target/Sparc/TargetInfo/CMakeLists.txt

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/TargetInfo/CMakeLists.txt`
Purpose: build rule for the SPARC target-info component.

Important symbols/configuration: defines `LLVMSparcInfo` from `SparcTargetInfo.cpp`, linking only `MC` and `Support`, and adds it to the `Sparc` component.

Dependencies/integration: this is the lightweight target-registration library used before full codegen/MC pieces are pulled in.

Risks: minimal; build dependency omissions would surface at link time.

Study notes: confirms target-info is intentionally isolated from codegen.
