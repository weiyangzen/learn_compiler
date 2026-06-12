# Research: sources/llvm-project/polly/lib/External/isl/isl_map_lexopt_templ.c

## Purpose

`isl_map_lexopt_templ.c` is a template for computing lexicographic optima of basic maps, maps, basic sets, and sets. Depending on the including macros, the result type is either an `isl_map`-like object or an `isl_pw_multi_aff`-like object, while the control flow for partial and full lexicographic min/max is shared.

The file wraps tableau-based parametric integer programming, handles disjunctive domains, aligns parameters for partial map optimization, and exposes generated min/max entry points.

## Important APIs and Data Structures

- `SF(TYPE,SUFFIX)` builds generated symbol names for the active result type and suffix.
- `SF(isl_basic_map_partial_lexopt,SUFFIX)()` delegates the actual basic-map optimization to `SF(isl_tab_basic_map_partial_lexopt,SUFFIX)()`.
- `SF(isl_basic_map_partial_lexmin,SUFFIX)()` and `SF(isl_basic_map_partial_lexmax,SUFFIX)()` select flags for minimum or `ISL_OPT_MAX` maximum.
- `SF(basic_map_partial_lexopt,SUFFIX)()` handles a basic map over a possibly disjunctive `isl_set` domain.
- `SF(isl_basic_map_lexopt,SUFFIX)()` and `SF(isl_map_lexopt,SUFFIX)()` set `ISL_OPT_FULL` to optimize over the map's own domain.
- Generated convenience wrappers include basic-set, map, and set `lexmin`/`lexmax` variants.
- The file uses `EMPTY(space)` and `ADD(res, res_i)` macros supplied by the instantiation to build and combine result objects.

## Control Flow

For a basic map with a supplied domain, `basic_map_partial_lexopt` first makes the domain disjoint. An empty domain produces an empty result in the basic-map space and optionally returns the empty domain through the `empty` output parameter. Otherwise, the first basic-set disjunct is optimized, and remaining disjuncts are optimized one by one; their result objects are combined with `ADD`, and their empty-domain pieces are merged with `isl_set_union_disjoint()`.

For full optimization, `ISL_OPT_FULL` bypasses domain disjunct handling and passes `NULL` for the domain to the basic-map optimizer. The basic-map optimizer itself is a thin wrapper around the tableau implementation and preserves whether the input is rational or integral through the basic map flags.

For map-level partial optimization, `SF(isl_map_partial_lexopt,SUFFIX)()` checks whether the map and domain set have equal parameters. If not, it requires named parameters on both spaces, aligns both operands, and then calls the aligned implementation declared in this template and defined by the including context.

## Dependencies

The template depends on optimizer flags `ISL_OPT_MAX` and `ISL_OPT_FULL`, map/set parameter alignment helpers, `isl_set_make_disjoint()`, `isl_set_plain_is_empty()`, `isl_set_union_disjoint()`, basic-map space accessors, and the tableau lexopt backend named through `SF(isl_tab_basic_map_partial_lexopt,SUFFIX)`.

It also depends on macro-provided result operations: `TYPE`, `SUFFIX`, `EMPTY`, `ADD`, and the aligned map optimizer body supplied elsewhere.

## Integration Points

This file is the shared generated front end for lexicographic optimization APIs. It connects public-style entry points such as generated `isl_map_lexmin`, `isl_map_lexmax`, `isl_set_lexmin`, and `isl_basic_map_partial_lexmin` to the lower-level tableau optimizer.

It also integrates with parameter-space management: partial map optimization refuses to silently align unnamed parameters and instead raises an invalid-space error through `isl_die()`.

## Risks

Disjunct handling assumes `isl_set_make_disjoint()` produces pieces suitable for `isl_set_union_disjoint()` when collecting empty-domain parts. The optional `empty` output is written repeatedly, so all generated result and error paths must preserve ownership carefully.

Parameter alignment is strict for unnamed parameters. Users of generated APIs may see errors if they pass structurally compatible but unnamed parameter spaces. Since the template can generate different result types, `EMPTY` and `ADD` implementations must preserve equivalent semantics across instantiations.

## Test and Build Signals

Build signals include successful instantiation for all lexopt result types that include this template. Test signals include integral and rational basic-map lexmin/lexmax, full map/set optimization, partial optimization over empty and multi-disjunct domains, correct reporting of domain points with no solution through `empty`, and errors for unaligned unnamed parameters.
