# Research: sources/llvm-project/polly/lib/External/isl/isl_aff.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3974f6375443_0001: lines 1-9733
- chunk_66cd48aa83e6_0002: lines 9734-10067

## Synthesized Findings

### chunk_3974f6375443_0001 lines 1-9733

# Chunk Research: chunk_3974f6375443_0001

Source path: `sources/llvm-project/polly/lib/External/isl/isl_aff.c`
Line range: 1-9733

## Scope

This chunk contains almost all of `isl_aff.c` up to the start of the final tail section. It implements isl affine expressions and much of the surrounding piecewise, multi, union, and multi-union affine API surface used by Polly's vendored isl copy.

The file is not a standalone implementation in the ordinary sense. It mixes handwritten affine-specific logic with extensive inclusion of isl template C files. The visible chunk defines the scalar `isl_aff` operations, then repeatedly configures templates for `isl_pw_aff`, `isl_multi_aff`, `isl_pw_multi_aff`, `isl_union_pw_aff`, `isl_union_pw_multi_aff`, `isl_multi_pw_aff`, and `isl_multi_union_pw_aff`. The requested range ends inside `isl_multi_union_pw_aff_apply_pw_multi_aff`, after it has fetched the domain space of `pma` but before it checks compatibility and builds the result.

## APIs And Data Defined

The central representation, declared in `isl_aff_private.h`, is used throughout this chunk:

- `isl_aff` is ref-counted with `ref`.
- `aff->ls` is the domain `isl_local_space`.
- `aff->v` is an `isl_vec` encoding denominator, constant numerator, and coefficients.
- If the first two vector elements, denominator and constant numerator, are both zero, the expression represents `NaN`.

Major API groups in this chunk:

- Allocation and lifetime: `isl_aff_alloc_vec`, `isl_aff_alloc`, `isl_aff_copy`, `isl_aff_dup`, `isl_aff_cow`, `isl_aff_free`, plus private validated allocation and vector/local-space take/restore helpers.
- Constructors: zero, NaN, rational value, variable, and parameter constructors for `isl_aff` and `isl_pw_aff`, including `isl_aff_zero_on_domain`, `isl_aff_val_on_domain`, `isl_aff_var_on_domain`, and `isl_aff_param_on_domain_space_id`.
- Space and dimension accessors: `isl_aff_dim`, `isl_aff_domain_dim`, `isl_aff_domain_offset`, `isl_aff_get_space`, `isl_aff_get_domain_space`, local-space getters, tuple/id/name setters, domain realignment, parameter alignment, and domain reset.
- Scalar affine arithmetic: constant and coefficient getters/setters/adders, negation, add/subtract, scale/scale-down, multiplication by constant affine expression, division by constant affine expression, floor, ceil, modulo, normalization, div expansion, div sorting, div plugging, and unused-div removal.
- Predicates and comparisons: zero, NaN, constant, equality, parameter matching, domain-space matching, coefficient sign, local involvement, dimension involvement, plain comparison, and hash calculation.
- Set construction from affine relations: positive, nonnegative, zero, equality, inequality, less/greater sets and basic sets, bind-to-parameter, and locus helpers for piecewise affine expressions.
- Piecewise affine API: the chunk instantiates standard piecewise templates, then supplies union max/min, min/max, conditional selection, list min/max, rational-domain marking, comparisons, order maps, truncating integer division quotient/remainder, and indicator functions.
- Multi-affine API: the chunk instantiates standard multi templates and implements matrix conversion, constant extraction, domain/range projection maps, identity wrappers, equalities substitution, scaling, lexicographic order sets, flattening, lifting, div alignment, pullback, substitution, and conversions from maps/sets.
- Piecewise multi-affine and union piecewise multi-affine API: product/range product, flat range product, union range-product pairing, range factor extraction, setting one output from a `pw_aff`, extracting one output as `pw_aff`/`union_pw_aff`, construction from domains and values, pullback/application against union piecewise multi-affine values, and conversion to/from maps, sets, union maps, union sets, `multi_pw_aff`, and `multi_union_pw_aff`.
- Multi-union piecewise affine API: conversion from `multi_aff`, `multi_pw_aff`, and `union_pw_multi_aff`; explicit-domain handling; zero-domain/range construction; union-map conversion; domain extraction; zero-set extraction; range intersection; and application of scalar, multi, piecewise scalar, and piecewise multi affine functions to a `multi_union_pw_aff`.

The chunk also defines local helper structs used by callbacks:

- `isl_union_pw_multi_aff_bin_data` for pairwise union `pw_multi_aff` operations.
- `isl_union_pw_multi_aff_get_union_pw_aff_data` for extracting one output dimension from each union part.
- `isl_union_pw_aff_pw_aff_on_domain_data`, `isl_union_pw_aff_val_on_domain_data`, and `isl_union_pw_multi_aff_multi_val_on_domain_data` for constructing union expressions over union-set domains.
- `isl_bind_id_data` for union binding to a parameter id.
- `isl_union_pw_aff_pullback_upma_data` for union affine pullback by union piecewise multi-affine functions.
- `isl_union_pw_aff_reset_params_data` and `isl_union_pw_multi_aff_reset_range_space_data` for rebuilding union hash tables after space changes.

## Control Flow

Most public functions follow isl's ownership convention: arguments annotated `__isl_take` are consumed on both success and failure, `__isl_keep` are borrowed, and returned objects use `__isl_give`. Error paths generally free all consumed inputs and return `NULL`, `isl_bool_error`, or `isl_stat_error`.

Common scalar `isl_aff` mutation flow:

1. Validate null pointers, spaces, dimensions, value types, and unsupported cases.
2. Treat `NaN` specially where documented, often preserving it or propagating it.
3. Call `isl_aff_cow` before mutation.
4. Call `isl_vec_cow`, `isl_local_space_*`, or take/restore helpers to update the vector and/or local space.
5. Normalize where arithmetic may have changed denominators, div order, or unused local variables.

Arithmetic flow:

- Addition first checks domain-space compatibility, handles `NaN`, merges local div definitions with `isl_merge_divs`, expands both expressions, combines numerators using gcd/lcm denominator logic, then normalizes.
- Floor rewrites a non-integral affine expression into quotient plus a new local div. It normalizes div coefficients and appends the new div coefficient to the affine vector.
- Scale and scale-down reduce common factors when possible and reject zero scale-down.
- Multiplication and division require at least one side, or the divisor side, to be constant. Division by zero produces `NaN`.

Piecewise control flow:

- Many operations align parameters, split onto shared domains, and call scalar callbacks per piece through template-generated helpers.
- Locus computations skip `NaN` pieces because comparisons with `NaN` are false.
- Min/max and list opt functions build disjoint domains using pairwise comparison sets, with list position used to break equality ties.
- `isl_pw_aff_cond` treats a condition involving `NaN` conservatively by returning a `NaN` over the whole condition domain.

Multi and union control flow:

- Multi-affine operations generally iterate over output positions, take each scalar affine, apply the scalar operation, and restore it.
- Pullback constructs preimage local spaces, then calls `isl_seq_preimage` to rewrite coefficient rows under a multi-affine map.
- Union operations iterate over all relevant parts, align parameters first, filter by tuple-space compatibility, and accumulate results in a newly allocated union object because changed spaces alter hash keys.
- Application of `multi_union_pw_aff` by affine expressions decomposes the affine into parametric constant, input coefficients, and recursive integer-div contributions, then combines the corresponding `union_pw_aff` values over the shared domain.

The chunk tail starts `isl_multi_union_pw_aff_apply_pw_multi_aff`: it aligns parameters between `mupa` and `pma`, fetches `mupa` and `pma` spaces, and stops before completing the equality check and output construction.

## State And Data Effects

- The mutable state is the ref-counted isl object graph: affine vectors, local spaces, sets/maps used as explicit domains, and union hash tables.
- `isl_aff` vector layout is a key invariant. Index `0` is the denominator, index `1` is the constant numerator, and variable coefficients start at index `2`, offset by the domain local-space offsets.
- Local-space div state is coupled to vector coefficients. Functions that add, remove, merge, sort, lift, or substitute divs must update both `aff->ls` and `aff->v` consistently.
- Parameter and tuple-space changes affect hash identities for union objects. Several functions rebuild result unions rather than mutating entries in place.
- Piecewise objects store domains on individual pieces. Operations such as shared-domain arithmetic, min/max, conditionals, and setting a `pw_aff` output split or intersect those domains.
- Explicit-domain multi objects, especially `multi_pw_aff` and `multi_union_pw_aff`, may carry a separate domain that must be preserved or transformed during conversion and pullback.
- `NaN` is encoded structurally in the affine vector and propagates through many arithmetic and comparison APIs. Some piecewise/union operations conservatively widen `NaN` to an entire shared domain rather than tracking exact NaN subdomains.

## Dependencies

Direct includes in this chunk:

- Private isl internals: `isl_ctx_private.h`, `isl_map_private.h`, `isl_union_map_private.h`, `isl_aff_private.h`, `isl_space_private.h`, `isl_local_space_private.h`, `isl_vec_private.h`, `isl_mat_private.h`, `isl_id_private.h`, `isl_val_private.h`, and `isl_point_private.h`.
- Public or shared isl APIs: `isl/constraint.h`, `isl_seq.h`, `isl/set.h`, and `isl_config.h`.
- Template implementation files: list, piecewise, union, multi, domain-factor, unbind-params, pullback, arithmetic, min/max, lexicographic comparison, optimization, and explicit-domain templates.

Important external helper dependencies visible in calls:

- Space/local-space operations: `isl_space_*`, `isl_local_space_*`, `isl_reordering_*`.
- Vector/matrix/sequence arithmetic: `isl_vec_*`, `isl_mat_*`, `isl_seq_*`, `isl_int_*`.
- Set/map operations: `isl_set_*`, `isl_basic_set_*`, `isl_map_*`, `isl_basic_map_*`, `isl_union_set_*`, `isl_union_map_*`.
- Constraint conversion: `isl_inequality_from_aff`, `isl_equality_from_aff`, `isl_constraint_*`.
- Parameter/div alignment: `isl_parameter_alignment_reordering`, `isl_merge_divs`, `isl_mat_cmp_div`.
- Template-generated APIs for piecewise, multi, and union types that are included into this file and then called by the handwritten code.

## Risks And Invariants

- Copy-on-write discipline is critical. Mutating `aff->v`, `aff->ls`, piece domains, or union entries without the matching COW step can corrupt shared objects.
- Vector and local-space dimensions must stay synchronized. Dropping, inserting, moving, expanding, or sorting dimensions requires matching vector edits and local-space edits.
- `isl_dim_in` is externally mapped to internal domain `isl_dim_set` for scalar affines. Missing this translation can reject valid calls or update the wrong coefficient.
- `isl_dim_out` is invalid for scalar affine coefficients because the scalar affine itself is the output. Many setters explicitly reject it.
- `NaN` semantics are nonstandard by design: it is not equal to anything, comparisons are false, arithmetic usually propagates it, and denominator access on NaN is invalid. Any new path must preserve these rules.
- Many routines assume local divs are known and sorted/normalizable. `isl_aff_alloc_vec` rejects unknown divs and non-set local spaces, while lower-level validated allocation bypasses those checks only for trusted callers.
- Several comments state that helpers such as `isl_aff_normalize`, `sort_divs`, and related div manipulation are meant for fresh or single-reference affines. Calling them on shared objects without COW would be unsafe.
- Rational-domain support is intentionally limited in some callbacks. For example positive and bind-id basic-set callbacks reject rational variants.
- Map-to-piecewise-multi-affine conversion assumes single-valuedness or recognizes narrow special cases such as affine hull extraction, div/mod patterns, and strides. Non-single-valued inputs must error rather than fabricate a function.
- Union operations frequently filter by matching tuple spaces. Nonmatching entries are ignored in pairwise operations, so correctness depends on exact tuple ids and aligned parameters.
- The requested range ends in the middle of a function, so the visible file slice is not C-syntactically complete by itself.

## Unresolved Cross-Chunk References

- `isl_multi_union_pw_aff_apply_pw_multi_aff` begins in this chunk but is completed after line 9733. Its space-equality check, 0D handling, loop over outputs, cleanup, and error path are outside this requested range.
- Functions after line 9733 are not part of this chunk, including explicit-domain preimage handling, `isl_multi_union_pw_aff_pullback_union_pw_multi_aff`, extraction to `isl_multi_pw_aff`, union `pw_multi_aff` unary range-factor operations, and affine evaluation helpers.
- Many APIs used here are generated by template includes. Their concrete expanded bodies are not visible as ordinary source in this file chunk and require resolving the included `isl_*_templ.c` files.
- Struct definitions for `isl_aff`, `isl_pw_aff`, and `isl_pw_multi_aff` come from `isl_aff_private.h`; this chunk relies on those layouts but does not define them directly.
- The exact semantics of lower-level local-space div manipulation, sequence substitution, map hull extraction, and union hash-table storage are in other isl source files.
- Public declarations and API export annotations are in corresponding isl headers outside this chunk, so external visibility cannot be fully audited from this implementation slice alone.


### chunk_66cd48aa83e6_0002 lines 9734-10067

# Chunk Research: chunk_66cd48aa83e6_0002

Source path: `sources/llvm-project/polly/lib/External/isl/isl_aff.c`
Line range: 9734-10067

## Scope

This chunk is the final slice of `isl_aff.c`. It starts inside the tail of `isl_multi_union_pw_aff_apply_pw_multi_aff`, then defines helpers and public APIs for multi-union piecewise affine pullback, extraction of a multi piecewise affine expression from a multi-union expression, range factoring of union piecewise multi-affine maps, and evaluation of a single affine expression at an `isl_point`.

The file ends at line 10067, so there is no later code in this source file outside the chunk. The beginning of the first visible function is outside the chunk and is needed to fully understand its setup and error label.

## APIs And Functions

- `isl_multi_union_pw_aff_apply_pw_multi_aff(...)` is only partially visible. The visible tail checks equality between the `mupa` space and the domain of `pma`, handles the zero-dimensional input special case, allocates a result over the range of `pma`, applies each output `isl_pw_aff` of `pma` to a copy of `mupa`, installs each resulting `isl_union_pw_aff`, then frees inputs or jumps to the shared error cleanup.
- `preimage_explicit_domain(...)` is a static helper that rewrites `mupa->u.dom`, the explicit domain of an `isl_multi_union_pw_aff`, through a preimage under an `isl_union_pw_multi_aff`. If the explicit domain is parameter-only, it intersects parameter constraints instead of computing a full union-set preimage.
- `isl_multi_union_pw_aff_pullback_union_pw_multi_aff(...)` is a public API that plugs `upma` into every element of `mupa`. It aligns parameters, copy-on-writes `mupa`, pulls back each contained `isl_union_pw_aff`, and updates an explicit domain through `preimage_explicit_domain` when present.
- `isl_multi_union_pw_aff_extract_multi_pw_aff(...)` is a public API that extracts a same-length `isl_multi_pw_aff` from a multi-union expression for one requested domain space, ignoring parameter differences. Nonmatching union elements become empty through `isl_union_pw_aff_extract_pw_aff`.
- `struct isl_union_pw_multi_aff_un_op_control` is a local callback bundle for unary operations over the base `isl_pw_multi_aff` entries of an `isl_union_pw_multi_aff`.
- `isl_union_pw_multi_aff_un_op_filter_drop_user(...)` and `isl_union_pw_multi_aff_un_op_drop_user(...)` adapt simple callbacks to the `isl_union_pw_multi_aff_transform` callback signatures that include a `void *user`.
- `isl_union_pw_multi_aff_un_op(...)` constructs an `isl_union_pw_multi_aff_transform_control` and delegates the actual traversal/reconstruction to `isl_union_pw_multi_aff_transform`.
- `isl_union_pw_multi_aff_range_factor_domain(...)` and `isl_union_pw_multi_aff_range_factor_range(...)` are public APIs for functions of shape `A -> [B -> C]`; they filter to wrapping ranges and collect either the `A -> B` or `A -> C` factor from each base `isl_pw_multi_aff`.
- `eval_void(...)` is a static evaluation helper for void points. It consumes the affine and point and returns `NaN`.
- `eval(...)` is a static arithmetic helper that evaluates an affine coefficient vector against lifted point coordinates, building a rational `isl_val` from the inner product numerator and the product of affine and point denominators.
- `isl_aff_check_has_domain_space(...)` validates that an affine expression's domain space exactly equals a provided point space.
- `isl_aff_eval(...)` is the public affine evaluation API. It validates space compatibility, returns `NaN` for a void point, lifts the point into the affine local space, evaluates `aff->v`, and consumes both inputs.

## Control Flow

The visible tail of `isl_multi_union_pw_aff_apply_pw_multi_aff` follows the usual isl ownership/error pattern: validate spaces and dimensions, special-case zero-dimensional input, allocate the result, fill each result component in a loop, then free owned inputs. The `error:` label frees both owned inputs and returns `NULL`.

`preimage_explicit_domain` first checks that `mupa` has an explicit domain, then obtains a private copy with `isl_multi_union_pw_aff_cow`. It branches on whether `mupa->u.dom` is parameter-only: parameter domains are updated by intersecting with the parameters of `domain(upma)`, while full domains are replaced by `isl_union_set_preimage_union_pw_multi_aff`.

`isl_multi_union_pw_aff_pullback_union_pw_multi_aff` aligns parameters in both arguments before mutation. It then loops over all set dimensions of `mupa`, gets each `isl_union_pw_aff`, pulls it back through a copy of `upma`, and stores it back into the same slot. After element updates, an explicit domain triggers the separate preimage path.

`isl_multi_union_pw_aff_extract_multi_pw_aff` builds a map space from the requested domain space to the range space of `mupa`, allocates a result `isl_multi_pw_aff`, converts the requested space to a one-output affine space, then iterates over every union expression slot to extract the matching `isl_pw_aff`.

The range-factor APIs are thin control wrappers. They fill a control structure with `isl_pw_multi_aff_range_is_wrapping` plus either `isl_pw_multi_aff_range_factor_domain` or `isl_pw_multi_aff_range_factor_range`, then rely on `isl_union_pw_multi_aff_transform` for traversal, filtering, and result collection.

`isl_aff_eval` has three paths: incompatible spaces or point-query errors go to cleanup and return `NULL`; a void point returns `isl_val_nan`; a normal point is lifted to the affine local space and evaluated through `eval`.

## State And Data Effects

- The chunk mostly manipulates owned isl objects through the library's `__isl_take`, `__isl_give`, and `__isl_keep` ownership conventions.
- `preimage_explicit_domain` mutates the explicit-domain field `mupa->u.dom` after copy-on-write, replacing it with either an intersected parameter set or a preimage union set.
- `isl_multi_union_pw_aff_pullback_union_pw_multi_aff` updates each element of `mupa` in place after copy-on-write by replacing union piecewise affine entries with their pullbacks.
- `isl_multi_union_pw_aff_extract_multi_pw_aff` creates a new `isl_multi_pw_aff`; it does not mutate the kept `mupa`.
- The range-factor wrappers create transformed `isl_union_pw_multi_aff` values and consume the input `upma`.
- `eval` uses temporary `isl_int` values for numerator and denominator, normalizes the resulting `isl_val`, and clears the temporaries before returning.
- `isl_aff_eval` consumes both `aff` and `pnt` on all paths. On non-void points, `pnt` may be replaced by the lifted point returned by `isl_local_space_lift_point`.

## Dependencies

- Earlier code in `isl_aff.c` provides the start of `isl_multi_union_pw_aff_apply_pw_multi_aff`, `mupa_apply_pw_multi_aff_0D`, `isl_multi_union_pw_aff_apply_pw_aff`, `isl_union_pw_aff_pullback_union_pw_multi_aff`, `isl_aff_peek_domain_space`, and many object allocation/access helpers used here.
- The pullback and extraction APIs depend on `isl_multi_union_pw_aff_*`, `isl_union_pw_aff_*`, `isl_union_pw_multi_aff_*`, `isl_union_set_*`, `isl_space_*`, and `isl_multi_pw_aff_*` helpers from isl's affine, union, set, and space layers.
- The range-factor wrappers depend on the transform contract of `isl_union_pw_multi_aff_transform` and `struct isl_union_pw_multi_aff_transform_control`, whose full definition is outside this chunk.
- Affine evaluation depends on point and local-space APIs: `isl_point_peek_space`, `isl_point_is_void`, `isl_point_get_ctx`, `isl_aff_get_domain_local_space`, `isl_local_space_lift_point`, and `isl_point_peek_vec`.
- Numeric evaluation depends on isl integer/vector helpers: `isl_seq_inner_product`, `isl_int_mul`, `isl_val_rat_from_isl_int`, and `isl_val_normalize`.
- Public declarations for the exported APIs are in isl headers such as `include/isl/aff.h`; generated C++ wrapper headers call these functions as well.
- External consumers visible by symbol search include schedule-band and schedule-node code for multi-union pullback, union-map code for extraction, and public C/C++ API users for affine evaluation and range factoring.

## Risks And Invariants

- Space alignment and equality checks are central invariants. The partially visible apply function requires the `mupa` space to match the domain of `pma`; `isl_aff_eval` requires the affine domain space to match the point space exactly.
- The chunk relies on isl's ownership discipline. Every successful path must consume inputs exactly once, while every error path must free partially transformed objects. Reordering calls around `__isl_take` arguments can easily introduce leaks or use-after-free defects.
- `isl_multi_union_pw_aff_pullback_union_pw_multi_aff` calls parameter-alignment helpers before an explicit `!upma` check. This is safe only if the helper/get-space functions preserve isl's normal NULL-tolerant behavior.
- The explicit-domain path reaches into `mupa->u.dom` directly. It must only run after the object is known to have an explicit domain and after copy-on-write has made direct mutation legal.
- `isl_multi_union_pw_aff_has_explicit_domain(mupa)` is used as a truth test before `preimage_explicit_domain`; if it returns an error value, the helper's own explicit-domain check provides the later error cleanup. This subtle behavior depends on negative `isl_bool` values being treated as true in C conditionals.
- The range-factor callbacks assume `control->filter` and `control->fn` are non-NULL in this local use. The struct comment allows a NULL filter in principle, but the wrapper unconditionally calls `control->filter`.
- `eval` assumes the affine vector and lifted point vector are dimensionally compatible and that the denominator product is valid under isl's internal representation. Those representation invariants are established outside this chunk.
- Void-point evaluation deliberately returns `NaN` rather than `NULL`; callers must distinguish semantic NaN from API failure.

## Unresolved Cross-Chunk References

- The declaration, initial parameter alignment, and setup for `isl_multi_union_pw_aff_apply_pw_multi_aff` are above line 9734 and are not fully visible in this chunk.
- The implementation of `mupa_apply_pw_multi_aff_0D` is just before this chunk and determines the zero-dimensional special case behavior reached at line 9747.
- `isl_union_pw_aff_pullback_union_pw_multi_aff` is defined earlier and contains the pairwise matching logic used by the multi-union pullback loop.
- The full definition and traversal semantics of `isl_union_pw_multi_aff_transform` and `struct isl_union_pw_multi_aff_transform_control` are outside the visible range, so this chunk only shows the adapter layer for range factoring.
- The internal definitions of `isl_multi_union_pw_aff`, its union member `u.dom`, and copy-on-write/reference-count rules are not in this chunk.
- The behavior of `isl_local_space_lift_point` and the exact vector layout used by `eval` are external to this range, although the code assumes denominator at element zero and coordinates following it.

