# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/prettyprint_call_site.yaml

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/prettyprint_call_site.yaml`
Purpose: checks that `DW_AT_call_origin` pretty-printing resolves the target DIE name and prefers linkage name over plain name when available. Important symbols are two `DW_TAG_call_site` DIEs: one targeting a declaration-only subprogram with linkage name `_Z2f2v`, the other targeting `f1`. Dependencies are YAML DWARF construction and dwarfdump reference pretty-printing. Integration role is call-site reference readability. Risk: exact name preference policy is the tested behavior.
