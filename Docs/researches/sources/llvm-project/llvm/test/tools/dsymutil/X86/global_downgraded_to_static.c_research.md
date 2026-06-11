# Research: sources/llvm-project/llvm/test/tools/dsymutil/X86/global_downgraded_to_static.c

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/global_downgraded_to_static.c`
Two-compilation-unit Darwin test for a global that becomes effectively static after partial linking and symbol export filtering. The important symbol is `_global_to_become_static`; the test checks debug-map dumping, not runtime behavior.
