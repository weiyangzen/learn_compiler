# Research: sources/rust/compiler/rustc_middle/src/mir/visit.rs

## Purpose

This file defines the MIR visitor framework. A macro generates both immutable `Visitor<'tcx>` and mutable `MutVisitor<'tcx>` traits with matching `visit_*` override points and `super_*` default traversal methods. The framework lets analyses and transformations inspect or mutate MIR bodies while preserving a consistent traversal contract over bodies, blocks, statements, terminators, rvalues, operands, places, constants, types, spans, source scopes, and debug information.

## Important APIs and Data Structures

- `make_mir_visitor!` is the main generator for visitor traits. It defines default `visit_*` methods that call corresponding `super_*` methods.
- `basic_blocks!`, `basic_blocks_iter!`, `extra_body_methods!`, and `super_body!` abstract differences between immutable visiting and mutable visiting with or without CFG invalidation.
- `visit_place_fns!` generates place/projection traversal helpers for immutable and mutable visitors.
- `TyContext` classifies why a type is being visited: return type, yield type, local declaration, user type, or source location.
- `NonMutatingUseContext`, `MutatingUseContext`, `NonUseContext`, and `PlaceContext` classify how a place/local is used: copy, move, inspect, borrow, drop, store, call destination, yield destination, asm output, storage marker, var debug info, and other non-use contexts.
- `PlaceContext` helper methods expose classification queries such as `is_use`, `is_place_assignment`, `is_place_projection`, `is_mutating_use`, `is_nonmutating_use`, `is_move`, `is_copy`, `is_storage_marker`, and related predicates.
- `VisitPlacesWith<F>` is a convenience visitor that runs a callback for each visited `Place`.

## Control Flow

Visitor control flow starts at `visit_body`, whose default traverses basic blocks, source scopes, local declarations, user type annotations, var debug info, required constants, yield type, and return type. `super_basic_block_data` walks statements with precise `Location` indices, visits after-last-statement debug infos at the terminator location, and then visits the terminator.

`super_statement` visits source info, statement debug infos, and then dispatches on every `StatementKind`. It assigns specific `PlaceContext` values to each place use. `super_assign` visits the destination as a mutating store before visiting the rvalue.

`super_terminator` visits source info and dispatches over `TerminatorKind`. Calls visit function operand, argument operands, function span, and destination place; returns logically visit the return local as a move; drops visit their place as a mutating drop; yields visit yielded value and resume argument; inline asm visits inputs, outputs, constants, and symbols according to operand kind.

`super_rvalue`, `super_operand`, `super_assert_message`, `super_const_operand`, `super_local_decl`, `super_var_debug_info`, and source/type helpers recursively visit their owned MIR components. `visit_location` allows targeted traversal of a single statement or terminator location.

## Dependencies

The file imports all MIR definitions through `crate::mir::*` and uses `CanonicalUserTypeAnnotation` from `crate::ty`. It depends on the syntax datatypes in `syntax.rs`, helper behavior from `statement.rs` and `terminator.rs`, and `Body`/`BasicBlockData` layout from the broader MIR module. It also depends on `ty::InstanceKind`, generic args, spans, source scopes, local declarations, constants, coverage kinds, inline asm operands, and statement debug info.

## Integration Points

Almost every MIR analysis or transform can implement `Visitor` or `MutVisitor` to inspect or rewrite MIR. The visitor's exhaustive destructuring style is an integration contract with `syntax.rs`: adding fields or variants should force compile errors here, prompting updates to traversal behavior and place-use classification.

Mutable visitors integrate with CFG cache invalidation through the generated body traversal macros. Place contexts are consumed by analyses that distinguish reads, writes, borrows, drops, storage markers, debug info, and projection-only traversal. Type and constant visiting integrates MIR traversal with the compiler's type-folding and type-visiting infrastructure without recursively destructuring all external type internals.

## Risks

- The file explicitly requires exhaustive field and variant matching. Using wildcards in new code can hide missing traversal for new MIR fields.
- Incorrect `PlaceContext` assignment can cause analyses to treat writes as reads, miss moves, or mis-handle debug-only uses.
- Mutable visitors can invalidate CFG-sensitive caches; the generated macros distinguish preserving and invalidating access, but implementors must choose the right traversal method.
- `Return` handling asserts that a mutable visitor did not mutate `RETURN_PLACE`; violating that invariant panics.
- Inline asm and coroutine/drop variants have nuanced places and locals; missing output or async-future visits can break dataflow.
- Since external types are generally not recursively destructured, visitors needing deep type inspection must combine this framework with type visitors/folders.

## Test and Build Signals

No tests are defined here. The strongest build signal is exhaustive matching: changes to MIR syntax should fail compilation until visitor traversal is updated. Behavioral coverage is indirect through every MIR pass using `Visitor` or `MutVisitor`, especially borrow checking, dataflow, MIR transforms, debug-info handling, inline asm handling, and coroutine/drop tests. The generated immutable and mutable traits themselves are validated by downstream implementations compiling against the visitor API.
