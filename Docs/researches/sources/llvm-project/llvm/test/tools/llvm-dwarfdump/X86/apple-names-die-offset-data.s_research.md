# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple-names-die-offset-data.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple-names-die-offset-data.s`
Targeted Apple accelerator-table test for non-zero `HeaderData Die Offset Base` with `DW_FORM_data4`. The CU defines only a `main` subprogram DIE, while `__apple_names` sets base `1` and stores a direct data-form DIE offset; the check ensures the base is not added for plain data forms. Dependencies are Mach-O DWARF parsing and Apple-names lookup via `-find=main`. Risk is subtle semantics: confusing `data` vs `ref` handling here would misresolve accelerator entries.
