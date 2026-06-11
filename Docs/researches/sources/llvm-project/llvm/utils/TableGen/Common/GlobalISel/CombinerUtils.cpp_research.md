# Research: sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CombinerUtils.cpp

Source group: `group-007278-38b98c6bc392`
Grouped report: `Docs/researches/groups/group-007278-38b98c6bc392_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CombinerUtils.cpp`
Purpose: implements a tiny string interning helper for GlobalISel combiner support code.

Important symbols/configuration:
- `insertStrRef(StringRef S)` interns non-empty strings into a static `StringSet<> Pool` and returns a pooled `StringRef`.

Dependencies:
- Uses LLVM `StringSet`.

Integration role:
- Preserves string storage lifetime for APIs that want stable `StringRef`s without owning strings directly.

Risks:
- Static pool grows monotonically for the life of the process.
- Empty strings bypass pooling and return a default-constructed `StringRef`.

Study notes:
- The header’s FIXME is relevant: this is a lightweight substitute for `UniqueStringSaver`.
