# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/filter-child-tag.yaml

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/filter-child-tag.yaml`
Purpose: tests `--filter-child-tag` / `-t`, including multiple tags, invalid tags, interaction with `--name`, and the fact that filtering is ignored without `--show-children`. Important structure is a YAML-authored CU containing a namespace, a struct `Foo` with members, a nested struct, and subprograms. Dependencies are `yaml2obj`, `llvm-dwarfdump`, and DWARF tree traversal/filtering. Integration role is command-line selection logic for child DIE display. Risk/study note: invalid-tag behavior is intentionally permissive here, so future strict validation would need test updates.
