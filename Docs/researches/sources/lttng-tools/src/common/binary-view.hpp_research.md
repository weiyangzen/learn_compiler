# Research: sources/lttng-tools/src/common/binary-view.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/binary-view.hpp`
- Purpose: C++ typed, non-owning view over raw binary memory for protocol/file decoding without copies.
- Important symbols: template `lttng::binary_view<ValueType>`, constructor size checks, `operator[]`, `value()`, architecture-specific unaligned access branch, exception macros `LTTNG_THROW_INVALID_ARGUMENT_ERROR` / `LTTNG_THROW_OUT_OF_RANGE`.
- Dependencies/integration: relies on `common/exception.hpp`, `fmt::format`, trivially-copyable constraint, and `std::memcpy` fallback for non-x86/ppc architectures.
- Risks/study notes: constructor rejects null data even for zero count; `begin()` may be unaligned; `operator[]` returns by value, not reference; size check uses `count * sizeof(ValueType)` without visible overflow guard.
