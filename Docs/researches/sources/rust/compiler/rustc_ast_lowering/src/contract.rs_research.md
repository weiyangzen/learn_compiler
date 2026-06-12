# Research: sources/rust/compiler/rustc_ast_lowering/src/contract.rs

## Purpose
This file lowers experimental function contracts into HIR expressions guarded by the `contract_checks` session flag. It preserves contract code for type checking even when runtime checks are disabled, relying on optimization to remove `if false` guarded code.

## Important APIs/Data Structures
- `LoweringContext::lower_contract` wraps a function body according to optional `requires` and `ensures` clauses.
- `lower_decls` lowers contract declarations and converts any tail expression into a statement.
- `lower_precond` emits a call to `LangItem::ContractCheckRequires`.
- `lower_postcond_checker` emits a call to `LangItem::ContractBuildCheckEnsures`.
- `lower_contract_check_just_precond` and `lower_contract_check_with_postcond` build guarded precondition/postcondition setup expressions.
- `wrap_body_with_contract_check`, `checked_return`, and `inject_ensures_check` ensure explicit and implicit returns pass through postcondition checking.

## Control Flow
`lower_contract` first lowers declarations so pre/postconditions can reference them. With both `requires` and `ensures`, it builds an optional ensures checker guarded by `contract_checks`, wraps the original body, and injects ensures checks on return values. With only `ensures`, it builds the checker without precondition statements. With only `requires`, it emits a guarded precondition block before the body. With neither, it lowers the body unchanged. `wrap_body_with_contract_check` installs `self.contract_ensures` while lowering the body so `checked_return` can intercept explicit returns, then wraps the implicit tail through `inject_ensures_check`.

## Dependencies
The file depends on `LoweringContext`, AST `FnContract`, HIR expression/statement builders, `rustc_hir::LangItem`, `rustc_span::DesugaringKind::Contract`, `Arc` for the allow-contracts marker, and `thin_vec` for injected unreachable-code attributes.

## Integration Points
Function body lowering calls this when a contract is present. Return expression lowering consults `checked_return` to preserve ensures checks for explicit returns. Lang items must exist for contract requires/ensures runtime support. Session flag `contract_checks` determines the lowered boolean guard.

## Risks
Lowering order is semantically important: declarations must precede conditions, and `contract_ensures` state must be scoped so it does not leak to later bodies. Injected identifiers such as `__ensures_checker` and `__ret` require fresh HIR ids and careful reuse. Because disabled contracts are still type-checked, generated HIR must remain valid in both enabled and disabled modes.

## Test/Build Signals
Contract feature tests should cover requires-only, ensures-only, combined contracts, explicit returns, implicit returns, declaration references, and disabled `contract_checks`. HIR/lowering builds catch lang-item or builder API drift.
