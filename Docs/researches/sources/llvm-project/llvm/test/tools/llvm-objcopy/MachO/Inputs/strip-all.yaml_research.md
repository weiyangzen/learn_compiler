# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-all.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-all.yaml`
- Purpose: General Mach-O strip fixture with mixed local/debug/external symbols, `__TEXT`/`__DATA`/`__LINKEDIT`, export trie, and function starts. It is designed to stress symbol-table and string-table pruning more than DWARF handling.
- Dependencies/integration/risk/study notes: Watch the `NameList` mix of stab-like/debug entries, `__common` section semantics, and exported `_mh_execute_header`, `_foo`, `_main`. Risk surface is misclassification of symbol kinds during stripping or failure to preserve non-symbol link-edit tables.
