# Research: sources/lttng-tools/src/common/locked-reference.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/locked-reference.hpp`
- Purpose: small RAII wrapper that returns a non-null reference together with an owning lock object so callers cannot accidentally use the referent outside the locking scope.
- Important symbols: template `lttng::locked_reference<WrappedType, UniqueLockType>`, storing `WrappedType& _value` and movable lock `_lock`, with pointer-like `operator*` and `operator->`.
- Dependencies/integration: generic C++ utility; intended for APIs that must transfer a held lock such as RCU read locks or mutex guards alongside lookup results.
- Risks/study notes: nullability is intentionally impossible, so failed lookups must be expressed by exception or alternate API; copying is compiler-defined by members, so usage should stay move-oriented.
