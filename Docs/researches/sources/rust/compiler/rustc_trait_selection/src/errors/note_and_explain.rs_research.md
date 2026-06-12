# Research: sources/rust/compiler/rustc_trait_selection/src/errors/note_and_explain.rs

## Purpose
This file builds explanatory notes for lifetime/region diagnostics. It translates a `ty::Region` into a human-facing description with optional source span, then combines that description with configurable prefix and suffix text to form a diagnostic note.

## Important APIs and Data Structures
- `DescriptionCtx` captures an optional span, a fluent selector kind, and a rendered argument for a region.
- `PrefixKind` and `SuffixKind` enumerate reusable message fragments such as "reference is valid for", "lifetime must outlive", "continues", and "as required by this binding".
- `RegionExplanation::new` is the public constructor inside the crate. It returns `None` for regions that should not get this note, such as placeholders or error regions.
- `impl Subdiagnostic for RegionExplanation` adds either a `span_note` or plain `note` with the assembled message.

## Control Flow
`DescriptionCtx::new` pattern-matches region kinds. Early and late named parameters are resolved through `TyCtxt` generics/HIR to find useful definition spans. Anonymous late parameters try `find_anon_type` first, then fall back to definition spans. `'static` uses the alternate span passed by the caller. Unexpected inference, bound, or erased regions trigger `bug!`, while placeholders and error regions are ignored. `RegionExplanation::add_to_diag` then formats the fluent-style message using the chosen prefix, description, and suffix selectors.

## Dependencies
The module depends on `rustc_errors` diagnostic formatting traits, `rustc_middle::ty` region definitions, `TyCtxt` HIR/generic lookup, `rustc_span` keywords and spans, and `find_anon_type` from inference nice-region diagnostics.

## Integration Points
Parent diagnostics in `errors.rs` and region error-reporting paths attach `RegionExplanation` as a subdiagnostic to explain where lifetimes were defined and how they relate. It serves as a focused formatting layer, not as the place where region constraints are solved.

## Risks
The mapping from internal region kinds to spans is delicate, especially for anonymous parameters and fallback HIR scopes. Calling this helper with inference or bound regions is considered a compiler bug. Message selectors must stay synchronized with fluent translations and diagnostic expectations.

## Test and Build Signals
UI tests involving lifetime mismatch notes are the main signal. Build-time checks catch missing trait impls or message argument type errors. Runtime assertions surface as ICEs if unsupported region kinds reach this layer.
