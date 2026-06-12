# Research: sources/rust/tests/ui/variance/variance-issue-20533.rs

## Purpose

`sources/rust/tests/ui/variance/variance-issue-20533.rs` is a Rust compiler UI-test source focused on variance inference, region variance, trait matching, and type parameter subtyping. The source anchors one regression or behavior check under `sources/rust/tests/ui/variance` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `use std::marker::PhantomData;`
- structs: `struct Wrap`, `struct Baked`, `struct AffineU32`, `struct ClonableAffineU32`
- functions: `fn foo`, `fn bar`, `fn baz`, `fn bat`, `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.

## Dependencies

- `use std::marker::PhantomData;`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/variance`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `variance inference, region variance, trait matching, and type parameter subtyping` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 5 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Inline `//~` annotations must continue matching the compiler diagnostics.
