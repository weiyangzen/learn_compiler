# Research: sources/llvm-project/llvm/test/MC/WebAssembly/import-name-invalid.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/import-name-invalid.s`
Purpose: negative parser coverage for malformed `.import_name` directives. It mirrors the `.import_module` error matrix: bad identifier, missing comma/value, trailing comma, and unterminated string. Risk: exact diagnostics are the payload. Study note: this keeps import field parsing behavior locked independently of module parsing.
