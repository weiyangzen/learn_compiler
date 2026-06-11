# Research: sources/llvm-project/llvm/test/TableGen/cast-multiclass.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/cast-multiclass.td`
Multiclass control-flow test using `!cast` from string names to records. `P<string AStr>` casts to `AClass`, feeds the `Cond` bit through `BoolToList`, and conditionally emits `SubDef`; `A0` should produce nothing, `A1` one def. Study note: this exercises record lookup plus list-driven multiclass expansion.
