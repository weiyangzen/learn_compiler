# Research: sources/rust-clippy/clippy_lints/src/swap.rs

## Purpose
Implements `ALMOST_SWAPPED` and `MANUAL_SWAP`. It detects failed two-assignment swaps, manual three-statement temporary swaps, and xor-swap idioms, recommending `mem::swap` or collection `.swap`.

## Important APIs/Data Structures
`Swap` checks each HIR block. `ExprOrIdent` lets the two-statement parser handle both assignments and `let` bindings. `IndexBinding` and `IndexBindingVisitor` build safe suggestions for indexed collection swaps by binding reused index expressions when needed.

## Control Flow
`check_block` runs `check_manual_swap`, `check_suspicious_swap`, and `check_xor_swap`. Manual swaps match `let tmp = a; b = c; c = tmp` with expression equality checks. Almost-swaps match two statements where the right sides mirror the left sides. Xor swaps match three `^=` assignments. `generate_swap_warning` validates that both locations can be mutably borrowed; if not, it detects same-slice/array/vector indexing and suggests `.swap(i, j)`.

## Dependencies
The lint depends on `eq_expr_value`, borrow compatibility checks, `std_or_core`, HIR block statement windows, snippet helpers, `Sugg`, type checks for slices/arrays/`Vec`/`VecDeque`, and source context handling.

## Integration Points
It avoids const contexts where `mem::swap` suggestions are not applicable. It integrates with Rust borrowing rules through `can_mut_borrow_both` and collection-specific swap APIs for indexed elements.

## Risks
Pattern recognition is syntactic and limited to adjacent statements. Suggestions for indexed swaps are complex because index expressions may be reused or evaluated with side effects; the helper attempts to bind indexes only when necessary, but applicability can still be downgraded.

## Test/Build Signals
No inline tests are present. UI tests should cover normal temporary swaps, almost-swaps, xor swaps, const-context suppression, indexed slice/vector swaps, borrow conflicts, comments/spans, and macro expansions.
