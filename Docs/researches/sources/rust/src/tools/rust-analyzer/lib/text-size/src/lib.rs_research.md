# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/src/lib.rs

## Purpose
This file is the crate root for `text-size`. It documents the crate's intended niche and exposes compact, type-safe text offset APIs.

## Important APIs/Data Structures
It declares modules `range`, `size`, and `traits`, conditionally declares `serde_impls`, and re-exports `TextRange`, `TextSize`, and `TextLen`.

## Control Flow
Compilation forbids unsafe code and warns on missing debug implementations and missing docs. On 16-bit pointer targets it emits a compile error because the crate assumes `usize >= u32`.

## Dependencies
The root depends only on its internal modules, plus optional serde support through `serde_impls`.

## Integration Points
Other crates import from this root rather than internal modules. The root-level docs explain when to prefer these newtypes over standard `usize` ranges.

## Risks
The public API is intentionally narrow. Adding exports here expands the crate contract. The target-width compile error protects conversion assumptions used in `TextSize`.

## Test/Build Signals
Any crate-level build verifies module wiring and the 16-bit target guard. Unit and integration tests in `tests/` cover the re-exported API.
