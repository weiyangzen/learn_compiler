# Research: sources/rust/tests/ui/rust-2018/proc-macro-crate-in-paths.rs
## Purpose
This listed file exercises Rust 2018 edition migration, keyword, path, extern crate, and lint behavior for `proc-macro-crate-in-paths`. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `derive_template`
- Attributes present: `#![crate_type = "proc-macro"]`, `#![deny(rust_2018_compatibility)]`, `#[proc_macro_derive(Template, attributes(template))]`.

## Control Flow
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.
- Procedural macro entry points or proc-macro-generated items participate in the tested behavior.

## Dependencies
- Imports: `proc_macro::TokenStream`.
- Extern crates: `proc_macro`.
- Notable library paths referenced: `proc_macro`.

## Integration Points
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `build-pass (FIXME(62277): could be check-pass?)`, `force-host`, `no-prefer-dynamic`, `needs-unwind compiling proc macros with panic=abort causes a warning`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![crate_type = "proc-macro"]`, `#![deny(rust_2018_compatibility)]`, `#[proc_macro_derive(Template, attributes(template))]`.
- Source size: 16 line(s), 409 byte(s), from the listed file only.
