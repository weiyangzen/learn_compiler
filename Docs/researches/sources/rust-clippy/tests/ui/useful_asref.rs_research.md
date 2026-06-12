# Research: sources/rust-clippy/tests/ui/useful_asref.rs

## Purpose
A check-pass counterexample showing an `as_ref` call that is required inside a trait implementation for a reference-to-slice receiver.

## Important APIs/Data Structures
Primary lint: `clippy::useless_asref`. Defines trait `Trait` with `as_ptr` and implements it for `&[u8]`, using `self.as_ref().as_ptr()`.

## Control Flow
The file has no runtime behavior beyond `main`; compile success is the test signal.

## Dependencies
Uses core `AsRef` behavior on slice references and Clippy lint gating with `deny`.

## Integration Points
Protects `useless_asref` from rejecting a legitimate method-resolution case in trait impls.

## Risks
A false positive here would break code that relies on `as_ref` to select the intended slice API.

## Test/Build Signals
Marked `//@ check-pass`; `cargo uitest` should compile without diagnostics despite `deny(clippy::useless_asref)`.
