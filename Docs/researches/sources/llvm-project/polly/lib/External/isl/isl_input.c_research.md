# Research: sources/llvm-project/polly/lib/External/isl/isl_input.c

## Purpose
`isl_input.c` is the main textual input parser for isl objects in Polly's vendored isl copy. It turns `isl_stream` token sequences into values, spaces, sets/maps, unions, affine expressions, piecewise affine expressions, multi-affine forms, qpolynomials, folds, and multi-union piecewise affine expressions. It also provides file/string read wrappers through included read templates.

## Important APIs/Data Structures
- `struct variable` and `struct vars` track identifiers introduced while parsing tuple dimensions, existential variables, parameter lists, and affine expressions.
- `isl_stream_read_val`, `isl_stream_read_space`, `isl_stream_read_obj`, `isl_stream_read_map`, `isl_stream_read_set`, `isl_stream_read_union_map`, `isl_stream_read_union_set`, `isl_stream_read_multi_aff`, `isl_stream_read_multi_union_pw_aff`, and `isl_stream_read_union_pw_qpolynomial` are key public stream readers.
- File/string frontends include `isl_basic_map_read_from_file`, `isl_basic_set_read_from_file`, `isl_map_read_from_file`, `isl_set_read_from_file`, `isl_union_map_read_from_file`, `isl_union_set_read_from_file`, `isl_vec_read_from_file`, and template-generated `*_read_from_str` functions.
- `struct isl_obj` is used as a type-erased parse result so generic object parsing can combine sets, maps, qpolynomials, folds, and union forms.

## Control Flow
- Token preprocessing is centralized by `next_token`, which folds numeric exponent syntax such as `x^y` before higher-level parsers see values.
- Affine parsing descends through `accept_affine`, `accept_affine_factor`, `accept_div`, `accept_minmax`, `affine_mod`, and list/ternary helpers. These functions build `isl_pw_aff` objects while consulting `struct vars` for identifier positions.
- Space and tuple parsing uses `read_params`, `read_tuple_space`, `read_tuple`, `read_map_tuple`, and related helpers to build `isl_space` and `isl_multi_pw_aff` descriptions before constraints are applied.
- Formula parsing uses comparator detection, list-comparison handling, existential parsing, conjunction/disjunction readers, and `add_constraint`/`construct_constraints` to incrementally intersect constraints into maps or sets.
- Object parsing (`obj_read_body`, `obj_read_disjuncts`, `obj_read`) routes ambiguous bodies into concrete isl object types, upgrades to union objects where needed, and supports schedule-like domain colon syntax.
- Later sections reuse the same grammar machinery to parse polynomial and affine families, including conditional domains, tuple-derived multi-affines, union piecewise affine forms, and multi-union piecewise affine tuples.

## Dependencies
- Depends on isl stream/token internals, object typing, maps/sets, affine and polynomial private structures, vectors/matrices, union set/map APIs, list APIs, and integer helpers from `isl_int`.
- Includes template files such as `isl_read_from_str_templ.c`, `isl_stream_read_with_params_templ.c`, `isl_stream_read_pw_with_params_templ.c`, `isl_multi_from_tuple_templ.c`, and `isl_multi_read_no_explicit_domain_templ.c`.
- Relies on stream helpers for lookahead/pushback, eating expected delimiters, YAML-like tokens only indirectly through list readers, and diagnostic reporting with source positions.

## Integration Points
- This file is the parsing gateway behind most public isl `*_read_from_file`, `*_read_from_str`, and `isl_stream_read_*` APIs used by Polly and tests to materialize schedules, domains, maps, sets, and affine expressions from textual forms.
- It integrates with printers by accepting the formats emitted by corresponding `isl_printer` implementations, including tuple notation, constraints, disjunctions, and union syntax.
- It feeds constructed objects into normalization/alignment APIs such as parameter alignment, tuple conversion, union extraction, and domain intersection before returning public objects.

## Risks
- Identifier lifetime and scope are manually managed with `vars_drop`; missing drops can leak symbols into later parse regions or reject valid inputs.
- The parser has many token lookahead/pushback paths; any imbalance can shift the grammar and produce misleading diagnostics.
- Ownership is intricate: most failures must free partially built isl objects, tokens, variable lists, and temporary spaces. Template-generated readers expand the surface area.
- Ambiguous grammar forms, especially tuple-vs-expression and set/map-vs-union object parsing, are sensitive to token ordering and special cases such as empty tuples and domain colons.

## Test/Build Signals
- Build signals are compile coverage of this translation unit and all included parser templates under the selected integer backend.
- Parser tests should exercise round-trips from printer output, malformed input diagnostics, parameterized spaces, existential formulas, list comparisons, polylib matrix input, affine/min/max/div/mod syntax, qpolynomials, union objects, and multi-union piecewise affine shared-domain syntax.
- Sanitizer or valgrind runs are useful because most defects here manifest as leaks, double frees, or use-after-free on error paths.
