# Research: sources/rust/src/tools/clippy/tests/ui/explicit_iter_loop.rs

## Purpose
This Clippy UI test fixture targets explicit `.iter()`/`.iter_mut()` in loops, linkedlist, similar names. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `iter`, `iter_mut`, `into_iter`, `issue_13184`, `issue14630`. structs: `NoIntoIter`, `IntoIterDiffTy`, `IntoIterDiffSig`, `IntoIterDiffLt`, `CustomType`. impls: `NoIntoIter`, `IntoIterator for &'_ IntoIterDiffTy`, `IntoIterDiffTy`, `IntoIterator for &'_ IntoIterDiffSig`, `IntoIterDiffSig`, `CustomType`. macros: `mac`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `iter`, `iter_mut`, `into_iter`, `issue_13184`, `issue14630` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`use core::slice`, `use std::collections::*`. Lints explicitly involved include `explicit_iter_loop`, `linkedlist`, `similar_names`, `needless_borrow`, `deref_addrof`, `unnecessary_mut_passed`, `msrv`.

## Integration Points
Lint configuration is declared through `deny(clippy::explicit_iter_loop)`, `allow(clippy::linkedlist,
    clippy::similar_names,
    clippy::needless_borrow,
    clippy::deref_addrof,
    clippy::unnecessary_mut_passed,
    dead_code,
    non_local_definitions)`. Expected diagnostics are embedded with compiletest `//~` annotations (19 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
The strongest build signal is the presence of 19 expected diagnostic marker lines.

## Source Notes
The fixture has 198 source lines and 4946 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
