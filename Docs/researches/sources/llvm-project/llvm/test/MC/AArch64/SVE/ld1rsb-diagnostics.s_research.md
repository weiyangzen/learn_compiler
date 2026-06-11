# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsb-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rsb-diagnostics.s`
Purpose: negative validation for signed replicated byte loads `ld1rsb`. Important checks enforce immediate range `[0,63]`, destination widths excluding `.b`, restricted predicates, and MOVPRFX incompatibility. Integration role: documents scalar-byte-load sign-extension into `.h/.s/.d` vectors. Risks/study notes: the destination-width constraints distinguish this from zero-extending `ld1rb`.
