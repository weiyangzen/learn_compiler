# Research: sources/llvm-project/llvm/test/TableGen/code.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/code.td`
Type/interpolation test for `code` values. Classes `A`..`D` show that `code` can round-trip as `code` and `string`, can be built via paste or `!strconcat`, and that `!cast<code>` is forbidden. Integration role is ensuring code-valued fields stay a restricted, backend-safe literal type.
