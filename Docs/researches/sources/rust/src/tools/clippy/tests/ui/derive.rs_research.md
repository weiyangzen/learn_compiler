# Research: sources/rust/src/tools/clippy/tests/ui/derive.rs

## Purpose
This Clippy UI test fixture targets non canonical clone impl, non canonical partial ord impl, needless lifetimes. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `clone`, `issue14558`, `main`. structs: `Qux`, `Lt`, `BigArray`, `FnPtr`, `Generic`, `Generic2`, `GenericRef`, `Packed`, `Valid`, `S`. unions: `Union`. impls: `Clone for Qux`, `Clone for Union`, `Clone for BigArray`, `Clone for FnPtr`, `Clone for Valid`, `Clone for S`. derives under test: `Copy`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `issue14558` isolate individual trigger shapes. Modules `issue15708`, `issue15842` group related examples and keep similarly named items from colliding. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`feature(unsafe_fields)`. Lints explicitly involved include `non_canonical_clone_impl`, `non_canonical_partial_ord_impl`, `needless_lifetimes`, `repr_packed_without_abi`, `expl_impl_clone_on_copy`.

## Integration Points
Lint configuration is declared through `allow(clippy::non_canonical_clone_impl,
    clippy::non_canonical_partial_ord_impl,
    clippy::needless_lifetimes,
    clippy::repr_packed_without_abi,
    dead_code)`, `warn(clippy::expl_impl_clone_on_copy)`, `expect(incomplete_features)`, `expect(clippy::expl_impl_clone_on_copy)`. Expected diagnostics are embedded with compiletest `//~` annotations (5 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 5 expected diagnostic marker lines.

## Source Notes
The fixture has 158 source lines and 2876 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
