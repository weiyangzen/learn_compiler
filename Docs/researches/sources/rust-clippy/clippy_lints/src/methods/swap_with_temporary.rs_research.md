# Research: sources/rust-clippy/clippy_lints/src/methods/swap_with_temporary.rs

## Purpose
Detects `std::mem::swap` calls involving mutable references to temporaries, where the swap is useless or can be replaced with assignment.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. `ArgKind` classifies each argument as a mutable reference to a place, macro place, temporary, or other expression. Helpers `emit_note`, `emit_lint_useless`, and `emit_lint_assign` build diagnostics.

## Control Flow
The check first verifies the callee is diagnostic item `mem_swap`. Each argument is classified using address-of syntax and type adjustments. Two temporary refs produce a no-effect lint; one temporary and one place produces an inefficient-swap lint with an assignment suggestion when the call is a statement or block tail.

## Dependencies
Uses adjustment analysis, syntactic place checks, HIR parent nodes, `Sugg`, and diagnostics with notes/suggestions.

## Integration Points
Emits `SWAP_WITH_TEMPORARY`. It is called for function-call expressions, not ordinary method calls.

## Risks
False positives around deref coercions would be serious, so `ArgKind::new` only marks temporaries when it can rule out place expressions and treats macro spans specially.

## Test/Build Signals
Tests should include temp/temp swaps, temp/place swaps, macro-generated refs, deref targets, statement versus expression contexts, and assignment suggestion formatting.
