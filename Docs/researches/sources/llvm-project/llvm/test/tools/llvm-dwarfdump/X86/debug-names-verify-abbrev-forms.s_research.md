# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-abbrev-forms.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-abbrev-forms.s`
- Purpose/role: stress test for `.debug_names` abbrev validation: wrong form classes, duplicate attributes, unknown forms, unknown tags, missing `DW_IDX_die_offset`, and multi-CU rules.
- Key points: it uses two separate name indexes to trigger both per-abbrev diagnostics and contribution-level rules when multiple CUs are indexed. This is a strong study file for the verifier’s semantic contract around `DW_IDX_*` attributes.
