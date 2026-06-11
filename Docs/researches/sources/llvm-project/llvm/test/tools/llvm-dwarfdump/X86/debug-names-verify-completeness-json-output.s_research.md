# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-completeness-json-output.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-completeness-json-output.s`
- Purpose/role: JSON-output version of name-index completeness verification, ensuring missing indexed DIEs are aggregated into category counts instead of verbose per-DIE text.
- Key points: the CU contains namespaces, variables, a subprogram, inline subroutine, and label that all should be indexed but are absent from an empty `.debug_names`. Important integration detail: `--verify-json` changes reporting shape while using the same semantic checks.
