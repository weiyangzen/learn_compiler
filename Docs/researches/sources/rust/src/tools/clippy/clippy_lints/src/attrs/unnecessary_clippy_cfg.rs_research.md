# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/unnecessary_clippy_cfg.rs

## Purpose
This helper implements `UNNECESSARY_CLIPPY_CFG`, warning when Clippy lint attributes are unnecessarily placed behind `cfg_attr(clippy, ...)`.

## Important APIs/Data Structures
`check(cx, cfg_attr, behind_cfg_attr, attr)` inspects the cfg predicate, the attribute guarded by it, and the original `Attribute`.

## Control Flow
The function requires the cfg predicate to be `clippy`, the guarded attribute name to be a lint level, and its arguments to include `clippy::...` lints. If all arguments are Clippy lints, it suggests replacing the whole `cfg_attr` with the guarded lint attribute. If only some are Clippy lints, it emits notes showing the direct Clippy-only attribute to write.

## Dependencies
It depends on parent constants, Clippy diagnostics, source text extraction, `itertools::Itertools`, rustc AST attribute style, lint `Level`, symbols, and applicability.

## Integration Points
`deprecated_cfg_attr::check` calls this while processing `cfg_attr` attributes.

## Risks
It depends on source text being available for machine-applicable full replacement. Partial replacement only emits a note, avoiding complex edits. It only handles direct `clippy` cfg predicates.

## Test/Build Signals
Tests should cover all-Clippy lists, mixed lint lists, inner and outer attribute styles, non-lint guarded attrs, and unavailable source snippets.
