# Research: sources/rust/compiler/rustc_hir_typeck/src/op.rs

## Purpose

`op.rs` implements type checking for Rust unary operators, binary operators, and compound assignment operators in `rustc_hir_typeck`. It decides whether an operation is a built-in scalar operation or an overloaded trait operation, records method calls for overloaded operators, enforces the built-in operand/result relationships, and emits focused diagnostics when an operator cannot be applied.

The file covers `a <op> b`, `a <op>= b`, and user-defined unary `!x`/`-x`. Short-circuiting `&&` and `||` are handled as non-overloadable boolean operations. Arithmetic, bitwise, shift, and comparison operators are first routed through trait-method lookup to keep inference flexible, then tightened to built-in behavior when both operand types are known built-in-compatible scalar types.

## Important APIs and Data Structures

- `FnCtxt::check_expr_assign_op` checks compound assignment, runs overloaded lookup, enforces built-in operand constraints when applicable, validates that the left side is assignable, and returns `()`.
- `FnCtxt::check_expr_binop` checks binary expressions. It special-cases `&&`/`||`, otherwise delegates to overloaded lookup and then possibly enforces built-in result typing.
- `FnCtxt::check_user_unop` checks overloadable unary operators through `Not` or `Neg` lang items.
- `FnCtxt::check_overloaded_binop` is the core binary/assignment path. It type-checks the left operand, creates a type variable for the right operand, looks up the operator method, checks the right operand against the selected input type, and computes the result.
- `FnCtxt::lookup_op_method` maps an operator to a trait method lookup using `lookup_method_for_operator`, registers obligations on success, and constructs/evaluates a diagnostic obligation on failure.
- `BinOpCategory` groups operators into `Shortcircuit`, `Shift`, `Math`, `Bitwise`, and `Comparison` for built-in typing rules.
- `Op` abstracts over `hir::BinOp` and `hir::AssignOp`, providing shared span/string/by-value access.
- `lang_item_for_binop` and `lang_item_for_unop` map HIR operator kinds to operator trait lang items and method symbols.
- `is_builtin_binop` and `deref_ty_if_possible` implement the file's built-in-operation classifier, including a one-layer immutable-reference relaxation.

## Control Flow

For compound assignment, `check_expr_assign_op` calls `check_overloaded_binop` with `Op::AssignOp`. If both operand types are non-inference variables and match a built-in category, `enforce_builtin_binop_types` adds the scalar constraints. It then calls `check_lhs_assignable`, with a diagnostic closure that can suggest dereferencing the left side if `*lhs <op>= rhs` would type-check better.

For ordinary binary operators, `check_expr_binop` first recognizes `&&` and `||`. Both operands are checked as coercible to `bool`; the divergence state after the left operand is restored because the right operand is conditional. For all other operators it calls `check_overloaded_binop`, then uses `is_builtin_binop` and `enforce_builtin_binop_types` to equate the overloaded result with the built-in result when the operands are known built-ins.

`check_overloaded_binop` intentionally treats most operators as overloadable first. For non-assignment binary operators, the left operand is checked and coerced to a fresh type variable so trait matching can infer a suitable supertype without overly strict lifetime equality. Assignment operators use the exact left type because assignment places must not be coerced away. The right operand starts as a fresh type variable, which is passed into operator lookup and then used as the expected type when checking the right expression.

`overloaded_binop_ret_ty` handles lookup results. Successful overloaded assignment or by-reference binary methods get autoref adjustments recorded on operands, then the method call and effect checks are written into typeck results. Failed lookups on error-typed operands return an error type. Other failures are passed to `report_binop_fulfillment_errors`.

`report_binop_fulfillment_errors` builds E0368/E0369 diagnostics, labels operand types, notes private-field shadowing candidates, notes unmet impls, checks for missing semicolons, suggests derefs/reborrows/function calls, handles string concatenation mistakes, suggests trait bounds on generic parameters, and emits raw-pointer arithmetic suggestions. The final result type is an error type tied to the emitted diagnostic.

Unary operator checking goes through `lookup_op_method` with no right operand. On failure it reports E0600, adds generic bound suggestions when possible, handles ambiguous block-expression parsing, and special-cases unsigned negation, including the `-1 as usize`-style `usize::MAX` suggestion.

## Dependencies

The file depends on `rustc_hir` for expression and operator forms, `rustc_middle::ty` for type construction, type classification, adjustments, and printing, `rustc_trait_selection` for obligation construction/evaluation, and `rustc_errors`/`rustc_span` for diagnostics and suggestions.

Local integration is through `FnCtxt`, `MethodCallee`, `Expectation`, `TreatNotYetDefinedOpaques`, and crate diagnostics in `errors`. Operator lookup depends on lang items for `Add`, `Sub`, `PartialOrd`, `Eq`, `Deref`, `Neg`, `Not`, and the assignment variants. Opaque types are treated as inference variables for operator lookup to allow pending opaque definitions to participate.

## Integration Points

`expr.rs` calls these APIs when it encounters HIR binary, assignment-op, and unary expressions. Successful overloaded lookups write method calls, operand adjustments, and effect obligations into `TypeckResults`, which later writeback, MIR lowering, and effect checking consume.

The file also integrates with assignment-place checking through `check_lhs_assignable`, coercion through `demand_coerce` and `check_expr_coercible_to_type_or_error`, diagnostics through `err_ctxt`, and trait-bound suggestions through obligation cause codes. Built-in operation enforcement complements trait lookup so primitive operators can still be evaluated and typed as language built-ins rather than only as library trait calls.

## Risks

The biggest risk is changing inference timing. The deliberate fresh-variable setup for binary operands prevents overly strict lifetime constraints and improves right-operand coercions. Resolving variables too early or using equality where coercion is intended can regress valid code or diagnostics.

Built-in and overloaded paths must remain aligned. `is_builtin_binop` and `enforce_builtin_binop_types` encode scalar rules for shifts, math, bitwise operations, and comparisons. Any mismatch can infer the wrong result type, especially for shifts, comparisons, references to scalars, and error recovery.

Diagnostics do extra probing that can itself perform inference. The failure path marks a delayed bug before diagnostic-only obligation evaluation to guard against accidentally stabilizing behavior through error recovery. Changes here can introduce inference side effects, duplicate diagnostics, or missed suggestions.

Operand adjustments are sensitive. Autoref insertion for by-reference operator traits, assignment operators, and right-hand reborrows must match what later lowering expects. Incorrect adjustments can produce borrow-checker failures or wrong method-call metadata.

## Test and Build Signals

Useful signals include rustc UI tests for binary and assignment operator errors, generic operator bound suggestions, string concatenation suggestions, raw pointer arithmetic suggestions, unsigned negation, `&&`/`||` divergence behavior, overloaded operator method calls, and reference/reborrow diagnostics.

Build-level signals are successful `rustc_hir_typeck` compilation, no ICEs from operator diagnostic fallback, and stable `TypeckResults` method-call and adjustment data for later stages. Tests should include both passing inference cases such as mixed references in arithmetic and failing diagnostics that exercise E0368, E0369, and E0600.
