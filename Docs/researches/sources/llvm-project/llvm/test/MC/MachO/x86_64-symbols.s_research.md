# Research: sources/llvm-project/llvm/test/MC/MachO/x86_64-symbols.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/x86_64-symbols.s`
Purpose: checks x86_64 Mach-O symbol emission across many shorthand sections, including cases where referenced local labels must remain materialized. Important symbols/configuration: `D*` symbols for section anchors, extra references in custom section `foo, bar` to `L4`, `L35`, `L36`, `L37`, and `L38`, and the resulting retained local labels in the symbol table. Integration role: validates interaction between temporary/local labels and later symbol-referenced expressions; risk is over-pruning locals or assigning them to the wrong merged string sections.
