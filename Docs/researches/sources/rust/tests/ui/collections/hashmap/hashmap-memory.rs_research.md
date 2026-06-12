# Research: sources/rust/tests/ui/collections/hashmap/hashmap-memory.rs

## Purpose
This Rust UI test covers HashMap/HashSet collection API behavior and lifetime checks. It is a compile-pass/run-pass regression fixture centered on `map`, `start_mappers`, `map_task`, `emit`, `ctrl_proto`, `putter` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `map`, `start_mappers`, `map_task`, `emit`, `map_reduce`, `main`.
- Local types, traits, aliases, or unions: `ctrl_proto`, `putter`, `mapper`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Collection APIs under test are standard-library maps, sets, vectors, or deque operations expressed directly in the fixture.

## Control Flow
The test constructs one or more collection values, performs a focused operation such as indexing, insertion, iteration, append, drop, or lifetime-sensitive borrowing, and then relies on compile errors or assertions to capture the intended behavior.

## Dependencies
- Direct imports or extern crates: `std::collections::HashMap`, `std::sync::mpsc::{channel, Sender}`, `std::str`, `std::thread`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; standard-library collection implementations.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `edition:2015`, `run-pass`, `needs-threads`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage.

## Test/Build Signals
Compiletest directives: `edition:2015`, `run-pass`, `needs-threads`. Build signal: the test must compile and execute successfully under compiletest.
