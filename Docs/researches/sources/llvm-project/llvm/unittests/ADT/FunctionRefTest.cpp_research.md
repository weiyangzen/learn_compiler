# Research: sources/llvm-project/llvm/unittests/ADT/FunctionRefTest.cpp

Source group: `group-007222-59f8c9ff1faa`
Grouped report: `Docs/researches/groups/group-007222-59f8c9ff1faa_research.md`

## `sources/llvm-project/llvm/unittests/ADT/FunctionRefTest.cpp`
- Purpose: validates non-owning `function_ref` nullability, copy semantics, overload resolution, and equality.
- Important symbols: default-constructed/null `function_ref<int()>`; `returns(...)` overload set for SFINAE checks.
- Dependencies/integration: uses `function_ref` from `STLExtras.h`; demonstrates that copying captures the underlying callable state directly rather than chaining references.
- Risks/study notes: `BadCopy` specifically probes lifetime/copy edge cases around moved and reset refs; equality is tested only for same underlying callable representation, not semantic equivalence.
