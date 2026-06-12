# Research: sources/rust/library/coretests/tests/panic/location.rs

## Purpose
This file tests `core::panic::Location` const behavior, accessors, formatting, equality, ordering, and lifetime behavior.

## Important APIs/Data Structures
It imports `Location` and declares helper modules `file_a`, `file_b`, and `file_c`. The `LOCATIONS` array stores a shuffled set of `(expected_order, &'static Location)` entries for equality and ordering tests.

## Control Flow
Const tests call `Location::caller`, `file`, `line`, and `column` in constant contexts. Runtime tests assert file/line/column values, debug formatting content, equality across known call sites, and sort order by location.

## Dependencies
It depends on exact source locations in this file and helper files. Comments explicitly warn that some tests depend on line and column numbers.

## Integration Points
The helper modules provide distinct call sites so `Location` ordering can compare file, line, and column differences. `panic.rs` includes this file as the panic test module.

## Risks
Any edit that shifts lines or columns can break exact assertions. Formatting changes to `Debug` or ordering semantics for `Location` can also fail the suite.

## Test/Build Signals
Passing tests confirm `Location` methods are const-capable, return expected metadata, format with file/line/column content, and implement equality/ordering consistently across call sites.
