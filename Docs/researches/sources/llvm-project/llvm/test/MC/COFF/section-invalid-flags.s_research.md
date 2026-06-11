# Research: sources/llvm-project/llvm/test/MC/COFF/section-invalid-flags.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/section-invalid-flags.s`
Purpose: negative validation of conflicting or malformed COFF section flags. Important cases are `"db"`, `"bd"`, and `.section .stack, "w", @nobits`; integration is section-flag parser correctness.
