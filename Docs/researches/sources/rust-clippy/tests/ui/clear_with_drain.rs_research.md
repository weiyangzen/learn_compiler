# Research: sources/rust-clippy/tests/ui/clear_with_drain.rs

## Purpose

This Clippy UI fixture exercises `clear_with_drain` lint behavior. Active lint configuration in the file targets `clippy::clear_with_drain` or closely related lint interactions. The source contains 21 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn vec_range`, `fn vec_range_from`, `fn vec_range_full`, `fn vec_range_to`, `fn vec_partial_drains`, `fn vec_deque_range`, `fn vec_deque_range_from`, `fn vec_deque_range_full`, `fn vec_deque_range_to`, `fn vec_deque_partial_drains`, `fn string_range`, `fn string_range_from`, `fn string_range_full`, `fn string_range_to`, `fn string_partial_drains`, `fn hash_set`, `fn hash_map`, `fn binary_heap`, `fn main`.
- Crate/item attributes include `#![allow(unused)]`, `#![warn(clippy::clear_with_drain)]`.
- Important exercised APIs include vector collections, string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include loops, macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 23: `//~^ clear_with_drain`; line 28: `//~^ clear_with_drain`; line 48: `//~^ clear_with_drain`; line 53: `//~^ clear_with_drain`; line 63: `for x in v.drain(..) {`; line 70: `//~^ clear_with_drain`.

## Dependencies

- Local/import dependencies: `use `std::collections::{BinaryHeap, HashMap, HashSet, VecDeque}``, `use `iterator is assigned     let mut v = vec![1, 2, 3]``, `use `iterator is used     let mut v = vec![1, 2, 3]``, `use `iterator is assigned and used     let mut v = vec![1, 2, 3]``, `use `the ranges are not full      let mut v = vec![1, 2, 3]``, `use `iterator is assigned     let mut deque = VecDeque::from([1, 2, 3])``, `use `iterator is used     let mut deque = VecDeque::from([1, 2, 3])``, `use `iterator is assigned and used     let mut deque = VecDeque::from([1, 2, 3])``, `use `the ranges are not full      let mut deque = VecDeque::from([1, 2, 3])``, `use `iterator is assigned     let mut s = String::from("Hello, world!")``, `use `iterator is used     let mut s = String::from("Hello, world!")``, `use `iterator is assigned and used     let mut s = String::from("Hello, world!")``, `use `the ranges are not full      let mut s = String::from("Hello, world!")``, `use `iterator is assigned     let mut set = HashSet::from([1, 2, 3])``, `use `iterator is assigned and used     let mut set = HashSet::from([1, 2, 3])``, `use `iterator is used     let mut set = HashSet::from([1, 2, 3])``, plus 6 more.

## Integration Points

- Located in Clippy UI test tree at `clear_with_drain.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::clear_with_drain`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 21.
- Sample expected markers: line 23: `//~^ clear_with_drain`; line 28: `//~^ clear_with_drain`; line 48: `//~^ clear_with_drain`; line 53: `//~^ clear_with_drain`; line 70: `//~^ clear_with_drain`; line 88: `//~^ clear_with_drain`; plus 15 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

