# Research: sources/llvm-project/llvm/test/DebugInfo/X86/eh-frame-invalid-version.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/eh-frame-invalid-version.s`
Purpose: same validation as above, but for version `2`, documenting that LLVM only supports `.eh_frame` CIE version `1`. Dependency is identical CIE-version gating. Study note: paired with version-zero test to pin both lower and upper invalid bounds.
