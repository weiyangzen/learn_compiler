# Research: sources/llvm-project/llvm/test/TableGen/field-access-initializers.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/field-access-initializers.td`
Regression test for field access in initializers with unresolved values. `B<A impl>` inherits `A` and assigns `value = impl.value`; instantiated `B1 : B<A1>` should keep `?`, not crash. It targets field-propagation safety when referenced fields are unset.
