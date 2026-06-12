# Research: sources/rust/tests/ui/sized-hierarchy/impls.rs

## Purpose
`impls.rs` is a Rust compiler UI test for sized hierarchy and pointee-sized bound validation. Rust UI coverage for the `Sized`/`PointeeSized` hierarchy, default bounds, trait alias elaboration, pretty-printing, and dyn rejection cases. Its visible test surface includes fn `needs_sized`, fn `takes_sized`, fn `needs_metasized`, fn `takes_metasized`, fn `needs_pointeesized`, fn `takes_pointeesized`. It is driven by //@ check-fail, //@ edition: 2024, and its inline markers indicate a compile-fail or diagnostic-shape signal with 27 diagnostic expectation(s).

## Important APIs and Data Structures
- line 13: `fn` `needs_sized` declared as `fn needs_sized<T: Sized>() { }`
- line 14: `fn` `takes_sized` declared as `fn takes_sized<T: Sized>(_t: T) { }`
- line 16: `fn` `needs_metasized` declared as `fn needs_metasized<T: MetaSized>() { }`
- line 17: `fn` `takes_metasized` declared as `fn takes_metasized<T: MetaSized>(_t: T) { }`
- line 19: `fn` `needs_pointeesized` declared as `fn needs_pointeesized<T: PointeeSized>() { }`
- line 20: `fn` `takes_pointeesized` declared as `fn takes_pointeesized<T: PointeeSized>(_t: T) { }`
- line 22: `fn` `main` declared as `fn main() {`
- line 119: `fn` `foo` declared as `fn foo(x: u8) -> u8 { x }`
- line 174: `type` `Foo` declared as `type Foo;`
- line 223: `struct` `StructEmpty` declared as `struct StructEmpty {}`
- line 229: `struct` `StructAllFieldsSized` declared as `struct StructAllFieldsSized { x: u32, y: u32 }`
- line 235: `struct` `StructAllFieldsMetaSized` declared as `struct StructAllFieldsMetaSized { x: [u8], y: [u8] }`
- line 243: `struct` `StructAllFieldsUnsized` declared as `struct StructAllFieldsUnsized { x: Foo, y: Foo }`
- line 252: `struct` `StructLastFieldMetaSized` declared as `struct StructLastFieldMetaSized { x: u32, y: [u8] }`
- line 259: `struct` `StructLastFieldUnsized` declared as `struct StructLastFieldUnsized { x: u32, y: Foo }`
- line 267: `enum` `EnumEmpty` declared as `enum EnumEmpty {}`
- line 273: `enum` `EnumAllFieldsSized` declared as `enum EnumAllFieldsSized { Qux { x: u32, y: u32 } }`
- line 279: `enum` `EnumAllFieldsMetaSized` declared as `enum EnumAllFieldsMetaSized { Qux { x: [u8], y: [u8] } }`
- ... 3 additional entries omitted from this compact per-file report

Directive and attribute surface:
- line 1: `//@ check-fail`
- line 2: `//@ edition: 2024`
- line 4: `#![allow(incomplete_features, internal_features)]`
- line 5: `#![feature(sized_hierarchy)]`
- line 6: `#![feature(coroutines, extern_types, f16, never_type, unsized_fn_params)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 8: `use std::fmt::Debug`
- line 9: `use std::marker::{MetaSized, PointeeSized}`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/sized-hierarchy` and contributes to the `sized-hierarchy` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/sized-hierarchy/impls.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `unsafe`, `feature`, `dyn`, `Sized`, `extern`, `async`, `PointeeSized`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Unsafe code or transmute usage makes layout, validity, and ABI assumptions part of the test contract.
- Unstable feature gates make the file sensitive to stabilization, feature renaming, and gate diagnostic changes.

## Test and Build Signals
- Source size: 305 line(s); detected named item count: 21.
- Inline diagnostic expectations: 27 marker(s).
- Compiletest directives: //@ check-fail; //@ edition: 2024
- Attributes/features: #![allow(incomplete_features, internal_features)]; #![feature(sized_hierarchy)]; #![feature(coroutines, extern_types, f16, never_type, unsized_fn_params)]
- Representative diagnostics: line 156: `//~^ ERROR the size for values of type `str` cannot be known at compilation time` | line 162: `//~^ ERROR the size for values of type `[u8]` cannot be known at compilation time` | line 168: `//~^ ERROR the size for values of type `dyn Debug` cannot be known at compilation time` | line 177: `//~^ ERROR the size for values of type `main::Foo` cannot be known at compilation time` | line 179: `//~^ ERROR the size for values of type `main::Foo` cannot be known`
- Source comments that document intent: line 11: `// This test checks that `Sized` and `MetaSized` are automatically implemented appropriately.` | line 23: `// `bool`` | line 28: `// `char`` | line 33: `// `i8``

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
