# Research: sources/rust-clippy/clippy_lints/src/manual_retain.rs

## Purpose
Implements `MANUAL_RETAIN`, replacing assignments that rebuild a collection through filtering and collecting with `.retain()`.

## Important APIs/Data Structures
`ManualRetain` stores MSRV. `ACCEPTABLE_METHODS` lists iterator constructors recognized for set/slice/VecDeque sources. Helpers cover `into_iter`, borrowed `iter().filter().copied/cloned().collect()`, `String::chars().filter().to_owned()`, map-specific closure rewriting, type checks, and final diagnostic emission.

## Control Flow
`check_expr` matches assignment where the right side ends in iterator `collect`. It invokes three checkers. `check_into_iter` handles moving collection iteration and has special map closure rewriting for `HashMap`/`BTreeMap`. `check_iter` handles borrowed iteration followed by `copied`/`cloned`. `check_to_owned` handles `String` retain via `chars().filter().to_owned()`. Each verifies the assigned left side is the same collection and the collection type supports `retain`.

## Dependencies
Uses type-dependent diagnostic items for iterator methods, `SpanlessEq`, type diagnostic names, MSRV gates for collection retain methods, and source snippets.

## Integration Points
Standalone late lint over assignment expressions. It integrates with standard collection APIs and string retain availability.

## Risks
Closure rewriting is conservative, especially for maps and reference patterns. Some suggestions may change closure parameter binding shapes if not tested across collection types.

## Test/Build Signals
Tests should cover `Vec`, `VecDeque`, sets, maps, `String`, `into_iter`, `iter().copied/cloned`, unsupported binding forms, MSRV gates, and expression equality failures.
