# Research: sources/llvm-project/llvm/test/TableGen/cast-typeerror.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cast-typeerror.td`
Negative type-check for `!cast`. `C<string name>` expects a `B`, but `Test : C<"A0">` resolves to `A0 : A`, so tblgen must emit an expected-type mismatch. Role is strict dynamic-type enforcement on record casts.
