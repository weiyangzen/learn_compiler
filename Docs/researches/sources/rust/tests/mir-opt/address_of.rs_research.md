# Research: sources/rust/tests/mir-opt/address_of.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `address_of_reborrow`; function `borrow_and_cast`; function `main`.
- Function surface: `address_of_reborrow`, `borrow_and_cast`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `address_of_reborrow`, `borrow_and_cast`, `main`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR address_of.address_of_reborrow.SimplifyCfg-initial.after.mir; // EMIT_MIR address_of.borrow_and_cast.SimplifyCfg-initial.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (2 `EMIT_MIR` lines).
