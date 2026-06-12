# Research: sources/rust/src/tools/clippy/tests/ui/derive_ord_xor_partial_ord.rs

## Purpose
This Clippy UI test fixture targets `Ord` and `PartialOrd` derive/impl asymmetry, unnecessary wraps, non canonical partial ord impl. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `eq`, `partial_cmp`, `cmp`, `main`. structs: `DeriveBoth`, `DeriveOrd`, `DeriveOrdWithExplicitTypeVariable`, `DerivePartialOrd`, `ImplUserOrd`, `DerivePartialOrdInUseOrd`, `Normalized`. traits: `Ord`. impls: `PartialEq<u64> for DeriveBoth`, `PartialOrd<u64> for DeriveBoth`, `PartialOrd for DeriveOrd`, `PartialOrd<DeriveOrdWithExplicitTypeVariable> for DeriveOrdWithExplicitTypeVariable`, `std::cmp::Ord for DerivePartialOrd`, `Ord for ImplUserOrd`, `Ord for DerivePartialOrdInUseOrd`. derives under test: `PartialOrd`, `Ord`, `PartialEq`, `Eq`, `Clone`, `Copy`, `Debug`, `Default`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Modules `use_ord`, `issue15708`, `issue16298` group related examples and keep similarly named items from colliding. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`use std::cmp::Ordering`, `use std::cmp::{Ord, Ordering}`. Lints explicitly involved include `derive_ord_xor_partial_ord`, `unnecessary_wraps`, `non_canonical_partial_ord_impl`.

## Integration Points
Lint configuration is declared through `warn(clippy::derive_ord_xor_partial_ord)`, `allow(clippy::unnecessary_wraps)`, `allow(clippy::non_canonical_partial_ord_impl)`, `expect(clippy::derive_ord_xor_partial_ord)`. Expected diagnostics are embedded with compiletest `//~` annotations (4 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 4 expected diagnostic marker lines.

## Source Notes
The fixture has 107 source lines and 2431 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
