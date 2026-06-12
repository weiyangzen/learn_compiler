# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/monomorphization.rs

## Purpose

This file monomorphizes and normalizes MIR bodies for const evaluation and MIR interpretation. It replaces type, const, and region parameters with provided generic arguments, structurally normalizes aliases, rewrites stored MIR types/constants/arguments, and returns cloned monomorphic MIR from salsa queries.

## Important APIs/Data Structures

- `Filler` is a `FallibleTypeFolder` carrying an inference context, trait environment, and substitution arguments.
- `try_fold_ty`, `try_fold_const`, and `try_fold_region` perform parameter substitution and alias normalization.
- `fill_ty`, `fill_const`, `fill_args`, `fill_operand`, and `fill_body` mutate stored MIR structures in place.
- Public queries: `monomorphized_mir_body_query` and `monomorphized_mir_body_for_closure_query`.
- Cycle handlers return `MirLowerError::Loop`.

## Control Flow

The public query creates a `Filler`, obtains the polymorphic MIR body or closure body from the database, clones it, and walks the clone. The walker updates local types, statement rvalues, aggregate type arguments, constants, allocation types, repeat lengths, call functions, call arguments, and switch discriminants.

When folding a type with aliases or parameters, the folder first substitutes nested parameters, then structurally normalizes aliases through `ObligationCtxt`, replaces remaining inference variables with errors, and folds again. Param types, consts, and early regions are read from the supplied `GenericArgs` by index; missing entries become `GenericArgNotProvided`.

## Dependencies

- Depends on next-solver folding traits, `TyKind`, `ConstKind`, `RegionKind`, `GenericArgs`, and inference context construction.
- Uses trait-solving normalization through `ObligationCtxt::structurally_normalize_ty`.
- Uses `ParamEnvAndCrate` and stored trait environments for normalization context.
- Depends on MIR data structures for statements, rvalues, operands, aggregate kinds, and terminators.
- Uses `Allocation` and `AllocationData` to rebuild allocation operands with monomorphized types.

## Integration Points

- MIR interpreter and const evaluation should call this even for empty substitutions because alias normalization can still be required.
- `db.monomorphized_mir_body` composes `db.mir_body` with generic substitution.
- Closure interpretation composes `db.mir_body_for_closure` with the same filling pass.
- Errors reuse `MirLowerError`, so monomorphization failures flow through the same reporting path as lowering.

## Risks

- Substitution is index-based; incorrect generic parameter ordering produces wrong types or `GenericArgNotProvided`.
- Allocation memory maps are cloned without recursively filling their contents, as noted by a FIXME.
- Alias normalization can leave errors or infer variables; the code rejects results containing non-lifetime errors.
- The pass intentionally avoids deep const normalization, so some const forms remain unevaluated.
- Missing substitutions for regions are reported only for `ReEarlyParam`; other regions are passed through.

## Test/Build Signals

- Interpreter and const-eval tests are primary validation because they consume monomorphized MIR.
- Generic trait, closure, array clone, RPIT, associated type, and const-generic tests exercise substitution and normalization.
- Cycle handlers returning `Loop` provide a clear query-cycle signal.
- A failure mentioning `GenericArgNotProvided` indicates a caller supplied an incomplete substitution list.
