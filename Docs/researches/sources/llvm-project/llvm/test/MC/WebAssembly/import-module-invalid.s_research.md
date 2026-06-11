# Research: sources/llvm-project/llvm/test/MC/WebAssembly/import-module-invalid.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/import-module-invalid.s`
Purpose: parser-diagnostic test for malformed `.import_module`. It covers non-identifiers, missing comma/field, trailing comma, and unterminated strings using `not llvm-mc`. Risk: output is entirely diagnostic-sensitive. Study note: syntax mirrors `.export_name`/`.import_name` patterns.
