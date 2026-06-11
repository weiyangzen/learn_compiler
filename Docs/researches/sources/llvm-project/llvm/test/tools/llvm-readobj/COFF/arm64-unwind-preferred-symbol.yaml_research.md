# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-preferred-symbol.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-preferred-symbol.yaml`
COFF YAML checking that unwind display prefers the external function symbol `func` over an internal label target from `.pdata` relocation resolution. Important symbols are `func`, `$LN4`, and the `.pdata` relocation against `$LN4`; integration is symbol-selection logic in readobj output. Risk is low but the test is sensitive to tie-breaking behavior.
