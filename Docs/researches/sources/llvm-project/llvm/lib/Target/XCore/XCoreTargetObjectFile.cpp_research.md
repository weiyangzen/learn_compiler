# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetObjectFile.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetObjectFile.cpp`
Implements XCore ELF section selection rules with XCore-specific CP-relative and DP-relative flags. `Initialize` pre-creates `.dp.*` and `.cp.*` sections, `SelectSectionForGlobal` chooses between CP-relative local read-only placement and DP-relative data placement with “large” variants above `CodeModelLargeSize`, and `getExplicitSectionGlobal` infers CP vs DP from a user section name. It depends on ELF flags, `MCContext`, data layout, and code model. Risks/study notes: explicit writable `.cp.*` sections are rejected; TLS/common sections are fatal; constant-section selection assumes object sizes never exceed the “large size” threshold used here.
