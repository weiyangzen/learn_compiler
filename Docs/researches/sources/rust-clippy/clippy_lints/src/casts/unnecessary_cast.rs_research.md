# Research: sources/rust-clippy/clippy_lints/src/casts/unnecessary_cast.rs

## Purpose
This file implements the `UNNECESSARY_CAST` cast sub-lint. It detects casts that preserve the same effective type, redundant numeric literal casts, and raw pointer casts to the same pointee and mutability. The implementation is deliberately conservative around type aliases, cfg-dependent aliases, inference-sensitive expressions, macro hygiene, borrow contexts, and method receiver inference.

## Important APIs and Data Structures
- `check(cx, expr, cast_expr, cast_from, cast_to) -> bool` is the public entry point used by the casts lint module after it has identified an `as` cast.
- `lint_unnecessary_cast` rewrites numeric literals by replacing `as Ty` with a literal suffix such as `1_i32`.
- `get_numeric_literal`, `fp_ty_mantissa_nbits`, and `contains_unsuffixed_numeric_literal` classify literal cases.
- `is_cast_from_ty_alias` walks expression trees with `for_each_expr_without_closures` and suppresses suggestions where aliases may be semantically useful.
- `MaybeParenOrBlock` controls whether the replacement should be emitted bare, parenthesized, or wrapped in a block.
- `ReceiverPathMode`, `ReceiverPathResult`, and the `walk_receiver_path_*` helpers model whether removing a cast could change method receiver inference.

## Control Flow
`check` first handles raw pointer casts where the source and target raw pointer kinds are identical, rejecting pointer aliases, inferred pointee types, and cfg-dependent HIR types. It then skips casts involving local bindings or function calls that expose type aliases, and rejects casts whose target is not a primitive type path. Numeric literal casts are handled next, including unsuffixed integer and float literals and exact integer-to-float cases that fit in the target mantissa. Finally, if the source and target `TyKind` are identical and the expression is not from an external macro, the code checks inference-sensitive receiver paths and macro contexts, determines whether parentheses or a block are needed, and emits a suggestion to remove the cast.

## Dependencies
The file depends heavily on rustc HIR and type APIs: `ExprKind`, `TyKind`, `Res`, `Node`, `LateContext`, `Adjust`, `Ty`, and `GenericArg`. It uses `clippy_utils` for diagnostics, snippets, numeric literal parsing, parent lookup, cfg/type alias detection, expression visiting, and symbol names. It imports `UNNECESSARY_CAST` from the parent `casts` module.

## Integration Points
This is a helper in the `casts` lint family rather than a standalone lint pass. The parent cast checker provides the cast expression, inner expression, and resolved source/target types. The helper returns `true` when it emitted a lint in cases where the caller may need to stop further cast linting.

## Risks
The main risk is changing type inference by removing a cast that fixed generic method resolution or receiver selection. The receiver-path walker mitigates that, but it is complex and sensitive to new HIR expression forms. Numeric literal suffix suggestions can also be wrong if source extraction loses signs, parentheses, or literal formatting. Macro hygiene and type aliases are intentionally guarded because removing casts there can reduce clarity or alter expansion behavior.

## Test and Build Signals
Relevant test signals would include Clippy UI tests for unnecessary casts involving aliases, raw pointers, unsuffixed literals, method chains, references to temporary casts, macros, and generic receiver inference. Build failures would most likely surface from rustc API drift around HIR patterns, `TyKind`, adjustment kinds, or diagnostic item symbols.
