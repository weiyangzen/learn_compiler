# Research: sources/rust/compiler/rustc_borrowck/src/diagnostics/var_name.rs

## Purpose

`var_name.rs` helps lifetime diagnostics identify the variable or argument associated with a universal region. It finds names and declaration spans for upvars and user-visible arguments so escaping-data errors can say which binding is valid only inside a closure/function and which binding was declared outside.

## Important APIs and Data Structures

- `RegionInferenceContext::get_var_name_and_span_for_region` is the main lookup. It returns `Option<(Option<Symbol>, Span)>`, allowing anonymous arguments with a span but no symbol.
- `get_upvar_index_for_region` finds a captured variable type whose free region equals the target `RegionVid`.
- `get_upvar_name_and_span_for_region` maps an upvar index to its root HIR variable name and span.
- `get_user_arg_index_for_region` finds the user-facing input index containing a region, skipping implicit inputs.
- `user_arg_index_to_local` translates a user argument index to a MIR `Local`.
- `get_argument_name_and_span_for_region` returns the MIR local name and source span for an argument.
- `body_uses_local` walks MIR places to suppress diagnostics for unused argument locals.

## Control Flow

The main lookup asserts that the region is universal. It first tries upvars because captured variables are known to be used. If no upvar contains the region, it searches user arguments by scanning unnormalized input types after implicit inputs. Argument results are returned only when `body_uses_local` finds a real use of the corresponding MIR local, avoiding labels on unused parameters.

The lower-level helpers use `TyCtxt::any_free_region_meets` over upvar and input types, then map indices back to HIR names/spans or MIR local declarations.

## Dependencies

The file depends on `RegionInferenceContext`, universal-region metadata, MIR `Body`, `Local`, `Place`, place visitors, local names as `IndexSlice<Local, Option<Symbol>>`, captured-place metadata, `TyCtxt`, `RegionVid`, and HIR span/name queries.

## Integration Points

`region_errors.rs` uses this file in `report_escaping_data_error` to produce labels for data escaping a closure/function body. `region_name.rs` also relies on the argument/upvar lookup helpers when naming anonymous regions.

## Risks

The lookup is heuristic: it returns the first matching upvar or argument type containing the region and skips arguments not used in MIR. Index handling must stay aligned with `implicit_inputs`, closure signatures, and `Body::args_iter`. Captured-place names use root variables rather than precise capture projections, as noted by the FIXME, so diagnostics may be less specific for field captures.

## Test and Build Signals

Signals include escaping-data UI tests for named arguments, anonymous arguments, closures with captures, unused arguments, implicit closure/function inputs, and nested captures. Build signals include stable MIR visitor APIs, captured-place metadata, and universal-region input/upvar indexing.
