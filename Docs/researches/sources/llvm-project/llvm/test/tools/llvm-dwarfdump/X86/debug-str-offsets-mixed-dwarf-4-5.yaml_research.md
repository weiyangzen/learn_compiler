# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-str-offsets-mixed-dwarf-4-5.yaml

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-str-offsets-mixed-dwarf-4-5.yaml`
- Purpose/role: YAML-driven object test ensuring a mixed DWARF4/DWARF5 file still verifies `.debug_str_offsets` using DWARF5 rules where applicable.
- Key points: one CU uses `DW_FORM_strp`; the other uses `DW_FORM_strx1` plus `DW_AT_str_offsets_base`. Integration note: `yaml2obj` makes this a compact schema-level test rather than hand-written assembly.
