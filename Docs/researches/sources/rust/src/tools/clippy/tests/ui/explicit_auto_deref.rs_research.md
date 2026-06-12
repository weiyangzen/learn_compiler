# Research: sources/rust/src/tools/clippy/tests/ui/explicit_auto_deref.rs

## Purpose
This Clippy UI test fixture targets explicit dereferences covered by auto-deref, borrowed box, needless borrow. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `callable_str`, `f`, `callable_t`, `f_str`, `f_string`, `f_t`, `f_ref_t`, `f_str_t`, `f_box_t`, `var`, and 21 more. structs: `S1`, `S2`, `S3`, `S4`, `S5`, `S6`, `X`, `Y`, `S7`, `Wrap`, and 2 more. enums: `E1`, `E2`. unions: `U`. traits: `CallableStr`, `CallableT`, `WithAssoc`. impls: `CallableStr for ()`, `CallableStr for i32`, `core::ops::Deref for S6`, `core::ops::Deref for Y`, `core::ops::Deref for S7`, `WithAssoc for String`. derives under test: `Clone`, `Copy`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `callable_str`, `f`, `callable_t`, `f_str`, `f_string`, `f_t`, `f_ref_t`, `f_str_t`, and 22 more isolate individual trigger shapes. Modules `issue_12969`, `issue_9841` group related examples and keep similarly named items from colliding. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`feature(closure_lifetime_binder)`, `use std::ops::Deref`, `core APIs`. Lints explicitly involved include `explicit_auto_deref`, `borrowed_box`, `needless_borrow`, `needless_return`, `ptr_arg`, `redundant_field_names`, `too_many_arguments`, `borrow_deref_ref`, `let_unit_value`, `needless_lifetimes`.

## Integration Points
Lint configuration is declared through `warn(clippy::explicit_auto_deref)`, `allow(dead_code,
    unused_braces,
    clippy::borrowed_box,
    clippy::needless_borrow,
    clippy::needless_return,
    clippy::ptr_arg,
    clippy::redundant_field_names,
    clippy::too_many_arguments,
    clippy::borrow_deref_ref,
    clippy::let_unit_value,
    clippy::needless_lifetimes)`. Expected diagnostics are embedded with compiletest `//~` annotations (46 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 46 expected diagnostic marker lines.

## Source Notes
The fixture has 433 source lines and 10078 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
