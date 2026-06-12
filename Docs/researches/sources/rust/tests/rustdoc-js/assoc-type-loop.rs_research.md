# Research: sources/rust/tests/rustdoc-js/assoc-type-loop.rs

## Purpose
Rust source fixture for rustdoc search behavior in `assoc-type-loop.rs`, defining the public API surface consumed by adjacent rustdoc-js expectations.

## Important APIs/Data Structures
Public/test declarations include struct `Transaction`, enum `Error`, trait `Acquire`, trait `Database`, trait `Connection`, trait `ConnectionOptions`, type `Database`, type `Connection`, type `Options`, fn `begin`. Implementation blocks exercise `impl Acquire<'t> for &'t mut Transaction<'c, DB> where <DB as Database>::Connection: Send,`. The crate is named `foo` for deterministic output paths.

## Control Flow
Compiletest invokes rustdoc for this crate, applies crate attributes and any auxiliary-build directives, then evaluates inline `//@` assertions against generated HTML/source output.

## Dependencies
source-level imports/reexports: use std::future::Future; use std::ops::{Deref, DerefMut}; use std::pin::Pin.

## Integration Points
Supplies crate items for adjacent rustdoc-js search expectations and generated search-index data.

## Risks
Small fixture size means accidental edits can remove the only item that the assertion depends on.

## Test/Build Signals
Source is 36 lines with 0 rustdoc directives. Expected output paths are rooted at crate `foo` where directives name generated pages. Build/test success is mostly indirect: dependent fixtures must compile and consume this crate without search or documentation drift.
