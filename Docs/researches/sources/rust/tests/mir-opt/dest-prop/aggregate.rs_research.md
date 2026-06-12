# Research: sources/rust/tests/mir-opt/dest-prop/aggregate.rs

## Purpose
This standalone test crate is a MIR optimization test focused on destination propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `dump_var`; function `rewrap`; function `swap`.
- Function surface: `dump_var`, `rewrap`, `swap`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `dump_var`, `rewrap`, `swap`.
- Notable call-like expressions or macro invocations include `feature`, `allow`, `custom_mir`, `copy`, `Return`, `new`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`; `std::mem::MaybeUninit`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- test-mir-pass: test-mir-pass: DestinationPropagation
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR aggregate.rewrap.DestinationPropagation.diff; // EMIT_MIR aggregate.swap.DestinationPropagation.diff
- FileCheck-style assertions: 8 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DestinationPropagation.
- MIR dump expectations present (3 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (8 assertion/comment lines).
