# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_unnamed_external.yaml

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_unnamed_external.yaml`
Purpose: negative parser test for a Mach-O external symbol entry with `n_strx = 0` and thus no name. `_anchor` is valid; the second external/common symbol is malformed, and JITLink must error cleanly instead of crashing. Integration role: robust symtab validation. Risk: YAML/schema sensitive.
