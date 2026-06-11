# Research: sources/lttng-tools/src/vendor/argpar/argpar.hpp

Source group: `group-007340-0deaf8b79f1f`
Grouped report: `Docs/researches/groups/group-007340-0deaf8b79f1f_research.md`

## `sources/lttng-tools/src/vendor/argpar/argpar.hpp`
Purpose: Thin C++ RAII/exception wrapper over the C `argpar` API.

Important symbols/configuration:
- Exception hierarchy: `Error`, `UnknownOptError`, `OptArgError`, `MissingOptArgumentError`, `UnexpectedOptArgumentError`.
- `OptArgErrorDescr` bundles descriptor reference plus `isShort` flag.
- `Item` owns a parsed `argpar_item_t` via `unique_ptr`; `OptItemView` and `NonOptItemView` expose typed accessors without copying.
- `Iter<OptionalItemT>` adapts `argpar_iter_next()` into `next()` that returns an optional-like type or throws typed exceptions / `std::bad_alloc`.

Dependencies:
- C++ standard library: `exception`, `memory`, `cstdlib`.
- C layer via `argpar.h`.

Integration role:
- Bridges C ownership/error conventions into idiomatic C++.
- The template contract on `OptionalItemT` lets downstream code use `std::optional<Item>`-style wrappers without hard-coding one concrete optional type.

Risks:
- `Item::asOpt()` / `asNonOpt()` do not perform runtime type checks; misuse relies on caller honoring `type()`.
- Exception-driven control flow means C++ callers must be built with exceptions enabled and treat parser errors as throws, unlike the C API’s status returns.
- `Iter::next()` stores raw pointers returned by C API immediately into owning `unique_ptr`; correctness depends on the C API always returning heap-allocated objects on success/error.

Study notes:
- The wrapper is intentionally minimal: almost all parsing semantics remain in C.
- `Error` stores the underlying C error object directly, so accessor methods still call C functions instead of duplicating logic.
