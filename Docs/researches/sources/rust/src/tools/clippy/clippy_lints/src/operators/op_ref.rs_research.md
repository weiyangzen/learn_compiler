# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/op_ref.rs

## Purpose

Detects needless references taken only to satisfy operator trait calls, especially comparisons like `&foo == &bar` where direct operands work.

## Important APIs/Data Structures

`check` maps each binary operator to its language trait and whether the operator normally autorefs. Helpers `in_impl` and `are_equal` suppress cases inside relevant trait implementations.

## Control Flow

The lint matches three shapes: both operands borrowed, only the left borrowed, or only the right borrowed. It checks Copy-ness and whether the unborrowed operand types implement the operator trait in the needed direction, then emits single-span or multipart suggestions to remove references.

## Dependencies

Depends on lang item trait IDs, `implements_trait`, `is_copy`, enclosing block/impl lookup, HIR type paths, snippets, and diagnostics.

## Integration Points

Called by `Operators::check_expr` for binary expressions unless macro-with-not suppression applies. It relies on type checking and trait resolution rather than hard-coded operator types.

## Risks

Trait impl contexts are tricky because references in an implementation may be intentional to avoid recursion or preserve semantics. Suggestion applicability can be reduced by snippets and non-Copy operands.

## Test/Build Signals

Signals include UI tests for comparison and arithmetic operators, one-sided and two-sided references, Copy vs non-Copy operands, trait impl bodies, and custom operator traits.
