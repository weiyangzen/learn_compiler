# Research: sources/llvm-project/llvm/test/MC/COFF/diff.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/diff.s`
Purpose: checks when COFF resolves same-section label differences eagerly and when it must preserve relocations, especially for function-typed symbols. Important symbols are `X/Y`, `_foobar`, `_baz`, `_rust_crate`, and expressions like `_foobar-_rust_crate`; integration is COFF relocation folding policy, with the main study note that function symbols keep relocations for VC linker compatibility (`/guard:cf`, `/incremental`).
