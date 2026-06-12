# Research: sources/rust/tests/mir-opt/ergonomic-clones/closure.rs

## Purpose
This standalone test crate is a MIR optimization test focused on closure. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `Foo`; `impl UseCloned for Foo`.
- Function surface: `ergonomic_clone_closure_move`, `ergonomic_clone_closure_use_cloned`, `ergonomic_clone_closure_copy`, `ergonomic_clone_closure_use_cloned_generics`.
- Type and value anchors: `Foo`.

## Control Flow
- Entry and helper functions: `ergonomic_clone_closure_move`, `ergonomic_clone_closure_use_cloned`, `ergonomic_clone_closure_copy`, `ergonomic_clone_closure_use_cloned_generics`.
- Notable call-like expressions or macro invocations include `feature`, `allow`, `from`, `cl`, `derive`, `copy`.

## Dependencies
- `use` imports: `std::clone::UseCloned`.
- Unstable features enabled: `ergonomic_clones`.

## Integration Points
- FileCheck-style assertions: 10 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Embedded diagnostic/FileCheck expectations present (10 assertion/comment lines).
