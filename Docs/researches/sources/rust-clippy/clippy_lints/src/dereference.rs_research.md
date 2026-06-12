# Research: sources/rust-clippy/clippy_lints/src/dereference.rs

## Purpose
This file implements four dereference-related lints: `EXPLICIT_AUTO_DEREF`, `EXPLICIT_DEREF_METHODS`, `NEEDLESS_BORROW`, and `REF_BINDING_TO_REFERENCE`. It analyzes chains of `*`, `&`, `deref`, and `deref_mut` operations and suggests simpler code when compiler autoderef/autoref would preserve behavior.

## Important APIs and Data Structures
- `Dereferencing` stores chain analysis state, skipped UFCS path expressions, current body tracking, `ref` binding candidates, and whether traversal is inside an impl of `Deref` or `DerefMut`.
- `State` models active chain kinds: deref method calls, dereferenced borrows, explicit derefs, explicit deref through field access, reborrows, and borrows.
- `StateData` stores the first expression in a chain and its adjusted type.
- `DerefedBorrow`, `RefOp`, `RefPat`, and `TyCoercionStability` hold rewrite and stability metadata.
- Helpers include `try_parse_ref_op`, `deref_method_same_type`, `is_in_method_chain`, `ty_contains_infer`, `ty_contains_field`, and `check_local_usage`.

## Control Flow
`check_expr` parses each expression as a reference operation, accumulates a chain state, and reports when the chain ends or must be flushed due to macros/proc macros. It uses expression use-site information and rustc adjustments to decide whether a borrow will be immediately dereferenced, whether an explicit deref is redundant, and whether a `deref()` method can be rewritten as operators. `check_pat` records `ref` bindings that bind references to references; later identifier uses determine whether to remove `ref` or add `&` at use sites. `check_body_post` emits accumulated pattern diagnostics. `check_item` and `check_item_post` suppress explicit deref method linting inside `impl Deref` and `impl DerefMut`.

## Dependencies
The file depends on a broad set of `clippy_utils` APIs for expression use sites, snippets, suggestions, type peeling, manual-drop adjustment checks, trait implementation checks, proc-macro detection, lint allow checks, and symbols. Rustc dependencies include HIR expressions, patterns, items, body IDs, typeck results, adjustments, auto-borrow metadata, type visitors, precedence, spans, and type stability/normalization APIs.

## Integration Points
This standalone pass owns a shared state machine for four lints because the same syntactic chains can produce different diagnostics depending on context. It integrates with rustc type adjustments and Clippy expression-use analysis to avoid rewrites that change receiver resolution, field access, reborrows, unsizing, or `ManuallyDrop` behavior.

## Risks
This is a high-risk lint implementation because small rewrite mistakes can change borrow semantics, moves, trait method dispatch, field lookup, or unsafe raw-pointer behavior. The code contains many guards for macro contexts, method chains, trait methods on references, inferred types, block-like expressions, arrays-to-slices, and `ManuallyDrop` in unions. New HIR expression forms or adjustment kinds may need state-machine updates.

## Test and Build Signals
Tests should cover explicit `deref`/`deref_mut`, UFCS forms, method chains, nested borrows and derefs, field access through deref, mutable reborrows, trait methods implemented on references, `ManuallyDrop`, raw pointers, arrays-to-slices, block expressions, ref bindings in patterns and or-patterns, macro spans, and impls of `Deref`. Build signals include rustc adjustment, HIR, type visitor, and expression-use API changes.
