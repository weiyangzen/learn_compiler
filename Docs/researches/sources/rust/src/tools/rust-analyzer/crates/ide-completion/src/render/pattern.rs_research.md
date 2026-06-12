# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/render/pattern.rs

## Purpose

`render/pattern.rs` renders struct and enum variant completions in pattern positions. It builds tuple, record, and unit patterns with snippet tabstops, handles omitted fields, adds type ascription for function parameter patterns, and marks missing match variants as more relevant.

## Important APIs/Data Structures

- `render_struct_pat` renders struct patterns and suppresses fieldless struct patterns.
- `render_variant_pat` renders enum variant patterns and supports qualified paths.
- `build_completion` constructs the final binding completion item.
- `render_pat`, `render_record_as_pat`, and `render_tuple_as_pat` generate actual pattern text.
- `PatternContext` contributes missing variants and parameter-position information.

## Control Flow

Struct rendering filters visible fields first and returns `None` for empty visible-field structs. Variant rendering also filters visible fields, computes the enum type, and chooses either a bare name when call parens already exist or a full pattern based on variant kind. `build_completion` then attaches docs, deprecation, detail, lookup text, relevance, and snippet/plain insert text.

## Dependencies

The file depends on HIR field and ADT metadata, `PatternContext`, `PathCompletionCtx`, `ParamContext`, `ParamKind`, shared `RenderContext`, `visible_fields`, and literal label/lookup formatters.

## Integration Points

Pattern completion producers call this module for destructuring suggestions in `match`, `let`, and parameter contexts. `render.rs` uses `render_macro_pat` for macro pattern resolutions and simple rendering for other path-like pattern completions; this file provides the specialized ADT pattern rendering.

## Risks

- Field visibility and non-exhaustive handling control whether `..` appears and whether completions are valid across crates.
- Struct patterns with no visible fields are intentionally suppressed; loosening this could suggest useless destructures.
- Function parameter ascription appends `: Type` only for a narrow top-level parameter context.
- Enum variant deprecation currently flows through `ctx.is_deprecated` in `build_completion`, not the enum-parent deprecation helper used elsewhere.

## Test/Build Signals

Signals come from pattern completion tests plus render tests for variants and non-exhaustive/private fields. Expected outputs check tuple and record snippets, missing match variant relevance, qualified patterns, and function parameter pattern insertion.
