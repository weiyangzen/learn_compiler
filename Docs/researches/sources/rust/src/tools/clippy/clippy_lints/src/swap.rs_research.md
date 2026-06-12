# Research: sources/rust/src/tools/clippy/clippy_lints/src/swap.rs

## Purpose

Implements `ALMOST_SWAPPED` and `MANUAL_SWAP`, detecting failed or manual swaps and suggesting `mem::swap` or collection `.swap`.

## Important APIs/Data Structures

Important structures include `ExprOrIdent`, `IndexBinding`, and `IndexBindingVisitor`. Helpers parse assignment or `let` statements, compare expressions with `eq_expr_value`, identify XOR-swap sequences, verify borrowability with `can_mut_borrow_both`, and build suggestions with `Sugg`.

## Control Flow

`check_block` runs three detectors. `check_manual_swap` matches `let tmp = a; a = b; b = tmp;`. `check_suspicious_swap` matches two-statement `a = b; b = a` style failed swaps. `check_xor_swap` matches three `^=` statements. `generate_swap_warning` chooses between `std/core::mem::swap(&mut a, &mut b)` and collection element `.swap(i, j)` if direct mutable borrows would overlap.

## Dependencies

Depends on HIR block statements, spanless expression equality, const-context detection, standard/core selection, borrow feasibility utilities, type information for slices/arrays/Vec/VecDeque, itertools, and diagnostics.

## Integration Points

Runs as a late block lint and integrates with both variable-level and collection-index swap idioms. It avoids `mem::swap` suggestions in const contexts and accounts for index temporaries that may need local bindings.

## Risks

Aliasing and side effects in indexed expressions are high risk, so the code falls back or lowers applicability when needed. The failed-swap lint is correctness-oriented but can be wrong if the duplicate assignment is intentional.

## Test/Build Signals

Tests should cover tmp swaps, almost-swaps, XOR swaps, arrays/slices/Vec/VecDeque index swaps, overlapping index expressions, const contexts, comments/snippets, macro contexts, and borrowability failures.
