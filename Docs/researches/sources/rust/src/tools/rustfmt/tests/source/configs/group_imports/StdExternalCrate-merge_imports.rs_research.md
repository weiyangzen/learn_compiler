# Research: sources/rust/src/tools/rustfmt/tests/source/configs/group_imports/StdExternalCrate-merge_imports.rs

## Purpose
Configuration-specific rustfmt source fixture for `group_imports=StdExternalCrate, imports_granularity=Crate` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Rustfmt option markers: `group_imports: StdExternalCrate`, `imports_granularity: Crate`. Fixture metrics: 17 lines, 2 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under group_imports=StdExternalCrate, imports_granularity=Crate; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
use imports: `chrono::Utc`, `super::update::convert_publish_payload`, `juniper::{FieldError, FieldResult}`, `uuid::Uuid`, `alloc::alloc::Layout`, `std::sync::Arc`, `alloc::vec::Vec`, `broker::database::PooledConnection`, `super::schema::{Context, Payload}`, `core::f32`, plus 1 more; depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/group_imports/StdExternalCrate-merge_imports.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `group_imports: StdExternalCrate`, `imports_granularity: Crate`.
