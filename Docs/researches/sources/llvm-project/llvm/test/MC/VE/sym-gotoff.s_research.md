# Research: sources/llvm-project/llvm/test/MC/VE/sym-gotoff.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/sym-gotoff.s`
Similar to `sym-got.s`, but uses `@gotoff_lo/@gotoff_hi` for `src` and then loads via GOT base. Dependencies are GOTOFF relocation handling and the same PC-relative GOT base sequence. Role is validating non-GOT-entry symbol addressing relative to GOT. Risk is low and relocation-writer focused.
