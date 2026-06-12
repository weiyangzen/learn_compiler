# Research: sources/rust/tests/ui/wf/wf-misc-methods-issue-28609.rs

## Purpose

`sources/rust/tests/ui/wf/wf-misc-methods-issue-28609.rs` is a Rust compiler UI-test source focused on well-formedness checking for types, signatures, predicates, and associated items. The source anchors one regression or behavior check under `sources/rust/tests/ui/wf` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `use std::marker::PhantomData;`, `use std::ops::`
- structs: `struct S`
- impl blocks: `impl<'a, 'b> S<'a, 'b>`, `impl<'a, 'b> Deref for S<'a, 'b>`, `impl<'a, 'b> Shl<&'b u32> for S<'a, 'b>`
- functions: `fn transmute_inherent`, `fn return_dangling_pointer_inherent`, `fn deref`, `fn return_dangling_pointer_coerce`, `fn return_dangling_pointer_unary_op`, `fn shl`, `fn return_dangling_pointer_binary_op`, `fn return_dangling_pointer_method`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Trait or inherent `impl` blocks define the obligations the compiler must accept, reject, or resolve during method selection.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.

## Dependencies

- `use std::marker::PhantomData;`
- `use std::ops::{Deref, Shl};`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/wf`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `well-formedness checking for types, signatures, predicates, and associated items` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 6 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Inline `//~` annotations must continue matching the compiler diagnostics.
