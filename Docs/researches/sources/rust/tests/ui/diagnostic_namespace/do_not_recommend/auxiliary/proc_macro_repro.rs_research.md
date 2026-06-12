# Research: sources/rust/tests/ui/diagnostic_namespace/do_not_recommend/auxiliary/proc_macro_repro.rs

## Purpose
Exercises the `#[diagnostic::do_not_recommend]` namespace and how it suppresses or validates suggestion behavior. In-file comments add: Parse input that looks like `fn f(arg: &mut Arg);` Emit output:

## Important APIs/Data Structures
Primary Rust items: `fn repro`. Important attributes: `#[diagnostic::on_unimplemented( message = "mutable reference to C++ type requires a pin -- use Pin<&mut Arg>", label = "use `Pin<&mut Arg>`" )]`, `#[diagnostic::do_not_recommend]`.

## Control Flow
`for` loops participate in pattern, iterator, or drop-scope checks; macros or procedural macros are part of the diagnostic surface; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Source-level dependencies: extern crate proc_macro; use proc_macro::{TokenStream, TokenTree, quote}. This auxiliary source is consumed by sibling UI tests rather than acting as the primary diagnostic assertion file.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use.
