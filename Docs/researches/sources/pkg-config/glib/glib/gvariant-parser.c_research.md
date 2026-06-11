# Research: sources/pkg-config/glib/glib/gvariant-parser.c

Source group: `group-007627-16a8863128a2`
Grouped report: `Docs/researches/groups/group-007627-16a8863128a2_research.md`

## `sources/pkg-config/glib/glib/gvariant-parser.c`

Purpose: implements GLib’s text-format `GVariant` parser, including tokenization, an internal AST, type inference/coalescing, and public entry points `g_variant_parse()`, `g_variant_new_parsed_va()`, `g_variant_new_parsed()`, and `g_variant_builder_add_parsed()`.

Important symbols/configuration:
- `G_DEFINE_QUARK (g-variant-parse-error-quark, ...)` defines the parser error domain used with `GVariantParseError`.
- `TokenStream` plus helpers (`token_stream_prepare()`, `peek()`, `consume()`, `require()`, `get()`) perform lightweight lexical scanning directly over the input buffer.
- `SourceRef` and `parser_set_error[_va]()` preserve byte-offset spans in error messages; many errors include `start-end` source coordinates.
- `AST`/`ASTClass` form a manual polymorphic tree with per-node `get_pattern`, `get_value`, and `free` methods.
- Pattern inference uses symbolic pattern chars such as `*`, `M`, `N`, `S`; `pattern_coalesce()` merges child patterns to infer a common type for arrays/dictionaries/variants.
- Concrete AST node families include `Maybe`, `Array`, `Tuple`, `Variant`, `Dictionary`, `String`, `ByteString`, `Number`, `Boolean`, `Positional`, and `TypeDecl`.

Dependencies:
- Heavy dependence on GLib core APIs: `GVariant`, `GVariantType`, `GVariantBuilder`, `GError`, `GString`, `GSlice`, string/Unicode helpers, and format-string construction via `g_variant_new_va()`.
- Validation of object paths and signatures relies on `g_variant_is_object_path()` and `g_variant_is_signature()` from the wider GVariant stack.

Integration role:
- Converts human-readable variant syntax into typed `GVariant` objects.
- Supports two modes: safe parsing from arbitrary text (`g_variant_parse`) and fatal-on-error format-style construction with `%` placeholders (`g_variant_new_parsed[_va]`).
- Bridges textual syntax to runtime type machinery: explicit declarations (`@type`, keywords like `int32`) or inferred types via AST pattern resolution.

Risks:
- `ast_array_append()` uses `2 ** n_items`; in C this is parsed as repeated unary `*`, not exponentiation, so the resize expression is suspicious and worth auditing against the original source/build history.
- `tuple_parse()` enforces a comma after the first tuple element, reflecting GVariant’s tuple grammar, but this is easy to misread as a bug when studying failures like `(1)`.
- `dictionary_parse()` uses `n_children == -1` to encode a single dict-entry form versus array-of-entries form; that sentinel matters for later value emission.
- `Positional` intentionally hands off a floating reference only once; repeated evaluation would be unsafe, and the code depends on that invariant.
- Error handling is robust, but many fatal paths in `g_variant_new_parsed_va()` end in `g_error()`, so this API is unsuitable for untrusted input.

Study notes:
- Read this file alongside the GVariant text-format docs; grammar is encoded procedurally, not by parser tables.
- The key conceptual split is: parse to AST first, then resolve/infer type second.
- `maybe_wrapper()` is important for understanding how indefinite patterns are wrapped into nested maybe containers after base-value parsing.
