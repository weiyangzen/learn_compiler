# Research: sources/rustfmt/tests/source/unsafe-binders.rs

## Purpose

This fixture covers rustfmt handling for the unstable `unsafe_binders` feature in return types, struct fields, tuple fields, impl headers, and empty binder lists.

## Important APIs and Data Structures

Important syntax includes `#![feature(unsafe_binders)]`, `unsafe<'a> &'a ()`, `unsafe<> ()`, function signatures, named and tuple structs, and `impl Trait for unsafe<'a> &'a ()`.

## Control Flow

Rustfmt parses the crate attribute, recognizes unsafe binder type syntax, and normalizes line breaks that intentionally split the `unsafe<'a>` binder from the reference type.

## Dependencies

It depends on rustfmt's support for current Rust parser syntax and on feature-gated grammar accepted by rustc.

## Integration Points

The fixture integrates with parser and type-formatting tests, ensuring newly supported unsafe binder syntax does not break formatting passes.

## Risks

Risks are parser lag for unstable syntax, incorrect joining/splitting around `unsafe<'a>`, and treating empty binders as malformed rather than formatable syntax.

## Test and Build Signals

Signals are rustfmt source-vs-target fixture comparisons and parser acceptance for `#![feature(unsafe_binders)]` test input.
