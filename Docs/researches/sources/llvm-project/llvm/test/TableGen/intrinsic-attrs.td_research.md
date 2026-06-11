# Research: sources/llvm-project/llvm/test/TableGen/intrinsic-attrs.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/intrinsic-attrs.td`
Intrinsic backend test for function and argument attribute tables. `int_random_gen` and `int_deref_ptr_ret` verify deduplicated attribute-set numbering, `AttributeSet` construction, and mapping tables emitted by `-gen-intrinsic-impl`. This is ABI/optimizer relevant because intrinsic attributes drive IR semantics.
