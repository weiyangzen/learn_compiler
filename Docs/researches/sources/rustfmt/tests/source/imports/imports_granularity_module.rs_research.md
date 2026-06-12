# Research: sources/rustfmt/tests/source/imports/imports_granularity_module.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-imports_granularity: Module`.

## Important APIs and Data Structures

Visible Rust surfaces include imports: `a::{b::c, d::e}`, `a::{f, g::{h, i}}`, `a::{j::{self, k::{self, l}, m}, n::{o::p, q}}`, `a::{r::s, t}`, `b::{c::d, self}`, `foo::{a::b, c::d}`, and 17 more; attributes: `cfg(test)`.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust use-tree syntax, conditional compilation attributes, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, imports, attributes, cfg gates.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments; changing cfg-gated item association; changing import grouping or comment ownership.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-imports_granularity: Module`
