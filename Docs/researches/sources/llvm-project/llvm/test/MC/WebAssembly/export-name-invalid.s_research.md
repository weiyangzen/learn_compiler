# Research: sources/llvm-project/llvm/test/MC/WebAssembly/export-name-invalid.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/export-name-invalid.s`
Purpose: parser-diagnostic coverage for malformed `.export_name` directives. It checks bad identifier tokens, missing commas/strings, trailing commas, and unterminated strings via exact line/column diagnostics from `not llvm-mc`. Risk: purely diagnostic; wording and column positions are intentionally pinned. Study note: valid syntax requires `.export_name <symbol>, <string-or-identifier>`.
