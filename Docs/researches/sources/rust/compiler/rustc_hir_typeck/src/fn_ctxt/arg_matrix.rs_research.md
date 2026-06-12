# Research: sources/rust/compiler/rustc_hir_typeck/src/fn_ctxt/arg_matrix.rs

## Purpose

`arg_matrix.rs` implements a small compatibility-matrix algorithm for explaining function argument mismatch diagnostics. Given a set of user-provided arguments and expected inputs, it determines whether mismatches are best described as invalid arguments, missing inputs, extra arguments, swapped arguments, or a larger permutation.

The goal is not to prove user intent exactly; it chooses a likely explanation that produces clearer diagnostics and better suggestions.

## Important APIs and Data Structures

- `ExpectedIdx` and `ProvidedIdx` are `rustc_index::newtype_index!` wrappers for expected parameter positions and user-provided argument positions. They include conversion helpers for index spaces that happen to align.
- Internal `Issue` represents matrix-local findings using current row/column positions: `Invalid`, `Missing`, `Extra`, `Swap`, and `Permutation`.
- Public `Compatibility<'tcx>` records whether a provided argument is compatible with an expected input, preserving an optional `TypeError<'tcx>` for incompatible cells.
- Public `Error<'tcx>` is the emitted diagnostic model using original `ProvidedIdx` and `ExpectedIdx` values.
- `ArgMatrix<'tcx>` stores `provided_indices`, `expected_indices`, and the two-dimensional compatibility matrix.
- `ArgMatrix::new()` builds the initial matrix from a caller-provided compatibility callback.
- `ArgMatrix::find_errors()` is the main API. It returns ordered `Error<'tcx>` values plus an `IndexVec<ExpectedIdx, Option<ProvidedIdx>>` mapping expected inputs to matched provided arguments.

## Control Flow

Construction fills every provided/expected pair with `Compatibility` from the callback. The matrix keeps separate index maps because rows and columns are removed as the algorithm explains parts of the call.

`find_errors()` first eliminates diagonal pairs that are already compatible. This prevents already-satisfied arguments from being reused to explain other parameters. It records those direct matches in `matched_inputs`.

The main loop repeatedly calls `find_issue()`. `find_issue()` scans the current matrix in source order, tracking the next unmatched index. It recognizes four direct situations: a useless provided argument and unsatisfiable expected input at the same position as `Invalid`, a useless provided argument as `Extra`, an unsatisfiable expected input as `Missing`, and a pair of off-diagonal compatible cells as `Swap`.

If no local issue is found, `find_issue()` searches for larger cycles by following compatible off-diagonal destinations. Cycles longer than two are represented as `Permutation`, while one- and two-element cycles are left to the satisfied/swap logic. `find_errors()` then removes the corresponding rows and columns, records matches for swaps and permutations, and keeps iterating until no provided or expected entries remain. If no issue is found in a pass, it must eliminate at least one newly satisfied diagonal pair; otherwise an assertion fires.

Finally, `find_errors()` sorts errors so errors of the same kind follow source order. The `Ord` implementation gives a stable diagnostic priority: invalid, extra, missing, swap, then permutation.

## Dependencies

This file has intentionally narrow dependencies: `core::cmp::Ordering`, `std::cmp`, `rustc_index::IndexVec`, and `rustc_middle::ty::error::TypeError`. It does not depend on `FnCtxt` directly. Callers supply the compatibility predicate and consume the resulting error descriptions.

## Integration Points

The matrix is designed for rustc HIR type-checking diagnostics where a call's actual argument expressions must be matched against expected function inputs. Its output can drive span labels and machine-applicable or multipart suggestions for removing extra args, adding missing args, swapping two args, or reordering several args.

`Compatibility::Incompatible(Option<TypeError<'tcx>>)` preserves type mismatch detail for `Error::Invalid`, allowing the higher-level diagnostic layer to report the underlying type error while still benefiting from matrix-level argument classification.

## Risks

The algorithm is heuristic. A matrix can have multiple valid explanations, and the chosen priority order affects diagnostics. The early diagonal elimination is important; without it, similarly typed parameters can cause a single invalid argument to be reported as both missing and extra.

Permutation detection follows the first compatible destination in each row and marks cycles longer than two. Rows with multiple compatible destinations are not exhaustively searched, so some possible reorderings may be missed or reported differently. Index bookkeeping is delicate because rows and columns are removed independently while original `ProvidedIdx` and `ExpectedIdx` values must remain stable.

The loop relies on the invariant that either an issue is removed or at least one diagonal satisfaction is eliminated. The assertion in the `None` branch is the main internal signal that the matrix reached an unhandled shape.

## Test/Build Signals

Build signals are straightforward because the module is self-contained and generic over the compatibility callback. Focused tests should cover equal valid calls, single invalid argument, missing argument, extra argument, one swap, multiple independent swaps, longer permutations, repeated compatible types, all-incompatible rows or columns, and mismatched provided/expected lengths.

Diagnostic regression signals should verify sorted output order and the `matched_inputs` map for satisfied arguments, swaps, and permutations. Edge tests should include ambiguous matrices with multiple compatible off-diagonal cells to confirm the chosen heuristic remains stable.
