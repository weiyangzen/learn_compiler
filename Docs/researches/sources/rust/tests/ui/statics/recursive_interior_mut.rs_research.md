# Research: sources/rust/tests/ui/statics/recursive_interior_mut.rs

## Purpose

`sources/rust/tests/ui/statics/recursive_interior_mut.rs` is a Rust UI-test source file for static item semantics. It acts as a check-pass compilation test, directives: check-pass, key declarations include static EMPTY_CHUNK, struct ChunkFooter, fn main and keeps the compiler behavior around `recursive_interior_mut.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `ChunkFooter`, `EmptyChunkFooter`
- Static declarations: `EMPTY_CHUNK`
- Fn declarations: `main`
- Impl declarations: `Sync for EmptyChunkFooter`
- Imported or linked items: `use std::cell::Cell`, `use std::ptr::NonNull`
- Exercised APIs and mechanisms: interior mutability via Cell.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Source-level dependencies: `use std::cell::Cell`, `use std::ptr::NonNull`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Compiletest directives: check-pass
- Expected mode: check-pass compilation test.
