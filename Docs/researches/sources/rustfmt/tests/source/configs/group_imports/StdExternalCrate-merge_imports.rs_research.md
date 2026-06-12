# Research: sources/rustfmt/tests/source/configs/group_imports/StdExternalCrate-merge_imports.rs

## Purpose

This file is a rustfmt configuration fixture for import grouping policy. The path encodes `group_imports` with scenario `StdExternalCrate-merge_imports`. In-file directives include `rustfmt-group_imports: StdExternalCrate`, `rustfmt-imports_granularity: Crate`.

## Important APIs and Data Structures

Visible Rust surfaces include imports: `chrono::Utc`, `super::update::convert_publish_payload`, `juniper::{FieldError, FieldResult}`, `uuid::Uuid`, `alloc::alloc::Layout`, `std::sync::Arc`, and 5 more.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust use-tree syntax, comment and doc-comment rewriting, unresolved crate paths used as syntax fixtures. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, imports.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments; changing import grouping or comment ownership.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-group_imports: StdExternalCrate` `rustfmt-imports_granularity: Crate`
