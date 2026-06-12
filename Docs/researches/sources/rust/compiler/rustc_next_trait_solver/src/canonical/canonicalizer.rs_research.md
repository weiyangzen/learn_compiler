# Research: sources/rust/compiler/rustc_next_trait_solver/src/canonical/canonicalizer.rs

## Purpose

`canonicalizer.rs` implements the folder that converts solver inputs and responses into canonical form. Canonicalization replaces inference variables, placeholders, parameters, and relevant regions with canonical bound variables so goals and responses can be cached and transported across inference contexts.

## Important APIs and Data Structures

- `NEEDS_CANONICAL` is the type-flag mask for values requiring canonicalization.
- `CanonicalizeInputKind` distinguishes `ParamEnv` from predicate canonicalization, mainly for `'static` handling.
- `CanonicalizeMode` distinguishes input canonicalization from response canonicalization and tracks `max_input_universe` for responses.
- `Canonicalizer` stores original variables, canonical variable kinds, lookup tables, type-variable sub-root mapping, and a type cache.
- `canonicalize_input()` returns original values plus a canonical `QueryInput`.
- `canonicalize_response()` returns a canonical response value.
- `canonicalize_param_env()` uses a global param-env cache when safe.

## Control Flow

Input canonicalization first canonicalizes the `param_env` while preserving `'static`, then canonicalizes the predicate and predefined opaque storage while erasing or placeholder-converting other free regions. The same variable list is reused so variables shared between the environment and predicate keep stable canonical indexes.

The folder turns unresolved type, region, and const inference variables into existential canonical variables. Input placeholders and generic parameters become placeholder canonical variables in the root universe. Response canonicalization preserves placeholders created inside the query and remaps universes so only universes beyond the caller's `max_input_universe` remain distinct.

`get_or_insert_bound_var()` deduplicates repeated generic args, switching to a lookup table after small inputs. Type inference variables additionally track `sub_root` so sub-unification roots are preserved in canonical variable kinds. `finalize()` computes the response max universe and interns canonical variable kinds through the interner.

## Dependencies

The file depends on `rustc_type_ir` folding, flags, canonical variable kinds, placeholder types/consts, `InferCtxtLike`, `CanonicalParamEnvCacheEntry`, and solver `QueryInput`. It calls the local `SolverDelegate` for interner access, universe lookup, opportunistic resolution checks, sub-unification roots, and param-env cache access.

## Integration Points

This is used by `canonical/mod.rs` to canonicalize solver goals, responses, and proof-tree states. It is on the hot path for query caching and candidate response creation. Its param-env cache integrates with the delegate's inference context cache, and its treatment of free regions shapes the external region constraints returned to callers.

## Risks

Canonicalization assumes inputs have been eagerly resolved enough that unresolved vars are roots. Incorrect universe remapping can allow values to name placeholders they should not name or lose constraints from query-created universes. `'static` handling differs between param-env and predicate canonicalization; mixing caches across those modes would be unsound. The `todo!()` for fresh const inference variables is an explicit unsupported case. Deduplication and sub-root tracking must remain aligned with response instantiation.

## Test and Build Signals

Signals include solver query-cache hits without context leakage, no debug assertions for unexpected infer/placeholders after canonicalization, stable canonical variable ordering, tests with free regions, `'static` bounds, placeholders, generic params, sub-unified inference variables, opaque storage, and canonical response instantiation across nested universes.
