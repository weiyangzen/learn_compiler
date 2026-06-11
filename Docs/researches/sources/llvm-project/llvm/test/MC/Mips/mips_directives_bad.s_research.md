# Research: sources/llvm-project/llvm/test/MC/Mips/mips_directives_bad.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips_directives_bad.s`
- Purpose/coverage: malformed-directive diagnostics for `.abicalls`, `.option`, and `.set`, checking tokenization, missing identifiers, and unknown option warnings.
- Notes: This is pure parser error coverage with `not llvm-mc` and stderr `FileCheck`. It is useful for frontend grammar work because it pins exact “unexpected token” vs “warning” behavior, including caret placement.
