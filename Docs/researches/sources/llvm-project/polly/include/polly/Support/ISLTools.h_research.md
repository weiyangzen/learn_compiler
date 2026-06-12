# Research: sources/llvm-project/polly/include/polly/Support/ISLTools.h

## Purpose

`ISLTools.h` declares Polly utilities for working with ISL sets, maps, union sets, union maps, scatter spaces, zones, reaching writes, and debug printing. It also extends ISL C++ list-like objects with forward iterators and adds helpers for safely converting `isl::size`.

## Important APIs/Data Structures

- `islAssert(const isl::size &)`: checks or marks ISL size error status depending on debug mode.
- `unsignedFromIslSize`: converts `isl::size` to `unsigned` after validation.
- `isl::noexceptions::isl_iterator<ListT>` plus `begin`/`end`: allows range-for iteration over ISL list wrappers.
- Schedule/scatter helpers: `beforeScatter`, `afterScatter`, `betweenScatter`, `getNumScatterDims`, `getScatterSpace`.
- Space extraction helpers: `singleton(isl::union_map, isl::space)` and `singleton(isl::union_set, isl::space)`.
- Identity and tuple transformation helpers: `makeIdentityMap`, `reverseDomain`, `shiftDim`, `distributeDomain`, `liftDomains`, `applyDomainRange`, `intersectRange`.
- Zone/value-flow helpers: `computeReachingWrite`, `computeArrayUnused`, `convertZoneToTimepoints`.
- Parameter helpers: `subtractParams`.
- Constant extraction: `getConstant(isl::pw_aff, ...)` and `getConstant(isl::map, ...)`.
- Debug output helpers: `dumpPw` and `dumpExpanded` overloads for C++ wrappers and raw ISL pointers.

## Control Flow

This file is almost entirely declarations plus small inline helpers. The iterator stores a pointer to the list and an integer position. `begin` constructs an iterator at position zero; `end` constructs one at `max(List.size().release(), 0)`. Dereference calls `get_at(Position)`.

The declared algorithms are documented by contracts in comments. They generally transform ISL relations by constructing lexicographic before/after sets, interval-like scatter ranges, identity maps, wrapped-domain rewrites, zone-to-timepoint conversions, and reaching-definition relations.

## Dependencies

The header includes:

- `llvm/ADT/Sequence.h` for `llvm::iota_range`
- `llvm/ADT/iterator.h` for `iterator_facade_base`
- `isl/isl-noexceptions.h`
- `<algorithm>` and `<cassert>`

It depends heavily on ISL's no-exception C++ wrapper types and LLVM iterator/range utilities.

## Integration Points

These declarations form common infrastructure for Polly analyses and transformations that need stable ISL manipulation. `rangeIslSize` is used by clients iterating over tuple dimensions. The zone and reaching-write helpers provide building blocks for dependence-like analyses and dead-code/value availability reasoning.

## Risks

- `islAssert` intentionally differs between debug and release builds: debug builds assert on size errors, while release builds mark error status as checked. Bugs can therefore surface earlier in debug builds.
- `singleton` relies on construction-time knowledge that a union contains at most one map/set; misuse can mask unexpected union spaces.
- Several functions return `nullptr` on invalid input or ISL operation limits according to comments. Callers must handle null ISL objects.
- Zone/timepoint semantics depend on inclusive boundary flags. A wrong flag can change whether same-timepoint reads or writes are considered visible.

## Test/Build Signals

The header guard is `POLLY_ISLTOOLS_H`. The inline code asserts ISL size validity in non-`NDEBUG` builds. The dump helpers are designed for debugger output rather than stable program behavior, while comments describe output normalization intended to make reduced ISL cases easier to compare.
