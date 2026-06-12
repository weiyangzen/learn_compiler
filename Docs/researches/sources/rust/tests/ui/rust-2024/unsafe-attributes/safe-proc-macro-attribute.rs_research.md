# Research: sources/rust/tests/ui/rust-2024/unsafe-attributes/safe-proc-macro-attribute.rs
## Purpose
This listed file exercises Rust 2024 unsafe attribute migration and diagnostics for `safe-proc-macro-attribute`. Source comments summarize the scenario as: [unknown_attr]~^ ERROR cannot find attribute `safe` in this scope. In compiletest terms, it is expected to type-check/compile without diagnostics.

## Important APIs/Data Structures
- fn `foo`
- fn `bar`
- fn `main`
- Attributes present: `#![warn(unsafe_attr_outside_unsafe)]`, `#[cfg(proc_macro_attr)]`, `#[safe]`, `#[safe(no_mangle)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Macro expansion is part of the control path; name resolution or diagnostics may occur after expansion rather than directly at the written call site.
- Procedural macro entry points or proc-macro-generated items participate in the tested behavior.

## Dependencies
- Imports: `safe_attr::safe`.
- Extern crates: `safe_attr`.
- Notable library paths referenced: `proc_macro`.

## Integration Points
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.

## Risks
- Edition-lint expectations are fragile around parser recovery, name-resolution suggestions, and machine-applicability classifications.

## Test/Build Signals
- Compiletest directives observed: `Anti-regression test for `#[safe]` proc-macro attribute.`, `revisions: unknown_attr proc_macro_attr`, `[proc_macro_attr] proc-macro: safe_attr.rs`, `[proc_macro_attr] check-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![warn(unsafe_attr_outside_unsafe)]`, `#[cfg(proc_macro_attr)]`, `#[safe]`, `#[safe(no_mangle)]`.
- Platform/configuration tokens seen in source: `cfg(proc_macro_attr)`.
- Source size: 22 line(s), 519 byte(s), from the listed file only.
