# Research: sources/rust/compiler/rustc_errors/src/timings.rs

## Purpose
This file implements a small timing-event helper for JSON diagnostics. It records start and end timestamps for high-level compilation sections such as codegen and linking.

## Important APIs and data structures
`TimingSection` identifies `Codegen` and `Linking`. `TimingRecord` stores a section plus microseconds elapsed since a handler origin. `TimingSectionHandler` owns an optional origin and a locked set of opened sections. `TimingSectionGuard<'a>` is an RAII guard that emits an end event on drop.

## Control flow
`TimingSectionHandler::new(enabled)` records an origin only when timing is enabled. `section_guard` checks that a section is not already open, emits a start event through `TimingSectionGuard::create`, and relies on guard drop for the end event. `start_section` and `end_section` provide manual control with duplicate-start and missing-end checks that emit compiler bugs through `DiagCtxtHandle`. `TimingRecord::from_origin` computes elapsed microseconds from `Instant::now()`.

## Dependencies
The file depends on `std::time::Instant`, `FxHashSet`, `Lock`, and `DiagCtxtHandle`. Emission leaves through `DiagCtxtHandle::emit_timing_section_start/end`, which the JSON emitter serializes as section timing records.

## Integration points
This module supports `--json=timings`-style output. Codegen and linker code can wrap work in `section_guard` or explicit start/end calls, and `JsonEmitter` maps sections to JSON names `"codegen"` and `"link"`.

## Risks
The RAII guard path emits start/end but does not update `opened_sections`, while `section_guard` checks the set without inserting; explicit `start_section`/`end_section` maintain the set. If mixed incorrectly, duplicate-section detection may not behave as expected. Drop-based end emission can be skipped by process aborts. Timestamps are relative and opaque, not wall-clock times.

## Test/build signals
There are no local tests. Build signal verifies the `DiagCtxtHandle` emitter hooks and timing section enum matches `JsonEmitter`. Runtime signal comes from JSON timing output consumers and any tests that validate duplicate start/end bugs.
