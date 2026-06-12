# Research: sources/rust/tests/mir-opt/building/user_type_annotations.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: This test demonstrates how many user type annotations are recorded in MIR for various binding constructs. In particular, this makes it possible to see the number of duplicate user-type-annotation entries, and whether that

## Important APIs/Data Structures
- Defined items: trait `MyTrait`; struct `MyStruct`; type alias `annotations`; const `FOO`; const `FOO`; `impl MyTrait<'static> for MyStruct`.
- Function surface: `let_uninit`, `let_uninit_bindless`, `let_init`, `let_init_bindless`, `let_else`, `let_else_bindless`, `match_assoc_const`, `match_assoc_const_range`.
- Type and value anchors: `MyTrait`, `MyStruct`, `annotations`, `FOO`.

## Control Flow
- Entry and helper functions: `let_uninit`, `let_uninit_bindless`, `let_init`, `let_init_bindless`, `let_else`, `let_else_bindless`, `match_assoc_const`, `match_assoc_const_range`.
- Notable call-like expressions or macro invocations include `unreachable`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0
- edition: edition: 2024
- EMIT_MIR targets: // EMIT_MIR user_type_annotations.let_uninit.built.after.mir; // EMIT_MIR user_type_annotations.let_uninit_bindless.built.after.mir; // EMIT_MIR user_type_annotations.let_init.built.after.mir; // EMIT_MIR user_type_annotations.let_init_bindless.built.after.mir; // EMIT_MIR user_type_annotations.let_else.built.after.mir; // EMIT_MIR user_type_annotations.let_else_bindless.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: compile-flags: -Zmir-opt-level=0; edition: 2024; skip-filecheck.
- MIR dump expectations present (8 `EMIT_MIR` lines).
