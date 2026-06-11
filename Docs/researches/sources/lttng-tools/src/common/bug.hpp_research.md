# Research: sources/lttng-tools/src/common/bug.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/bug.hpp`
- Purpose: defines `LTTNG_BUILD_RUNTIME_BUG_ON(EXPR)`, a hybrid compile-time/runtime fatal assertion.
- Important symbols: `__builtin_constant_p`, `static_assert(!_lttng_bug_constexpr_result, "BUG_ON triggered")`, fallback `std::abort()`.
- Dependencies/integration: intended for invariants that should fail at compile time when constant-foldable, otherwise abort at runtime.
- Risks/study notes: header uses `std::abort()` but does not include `<cstdlib>` here; macro evaluates `EXPR` at runtime when not constant; suitable for hard bugs, not user-input validation.
