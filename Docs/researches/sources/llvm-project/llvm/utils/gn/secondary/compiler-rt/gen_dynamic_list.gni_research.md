# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/gen_dynamic_list.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/gen_dynamic_list.gni`
Defines `gen_dynamic_list`, a template that uses `llvm-nm` and `gen_dynamic_list.py` to emit `.syms` files for sanitizer/static libraries on non-mac/non-win platforms. On unsupported platforms it degrades to a no-op `source_set`. Study it as ELF-focused symbol-export plumbing.
