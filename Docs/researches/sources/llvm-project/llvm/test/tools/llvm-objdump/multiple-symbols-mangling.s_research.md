# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/multiple-symbols-mangling.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/multiple-symbols-mangling.s`
Purpose: shows tie-breaking between multiple same-address symbols is based on raw names, not demangled names. Important symbols are `aaaa` and `_Z4bbbbv`; with `--show-all-symbols` and `--demangle`, order should still reflect raw sorting. Integration role is symbol-order policy under demangling; risk is sorting changes.
