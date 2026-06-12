# Research: sources/rustfmt/src/utils.rs

## Purpose
This module provides small formatting and source-analysis utilities shared across rustfmt. It centralizes keyword rendering, visibility/external ABI text, mutability/constness/defaultness/safety helpers, attribute filtering, line-width calculations, skip-annotation detection, span construction, comment-aware newline counting, and other low-level helpers.

## Important APIs/Data Structures
- `skip_annotation` and `depr_skip_annotation` define accepted skip marker symbols.
- `rewrite_ident`, `format_visibility`, `format_extern`, `format_constness`, `format_safety`, `format_mutability`, and related helpers render common AST modifiers.
- Width helpers such as `first_line_width`, `last_line_width`, `last_line_used_width`, `trimmed_last_line_width`, `extra_offset`, and `last_line_extendable` underpin layout decisions.
- Attribute helpers include `filter_attributes`, `inner_attributes`, `outer_attributes`, `contains_skip`, and skip/meta detection helpers.
- Span/text helpers such as `mk_sp`, newline counters, and comment/code classifiers integrate with snippet preservation.

## Control Flow
Most functions are pure conversions or inspections. Formatting helpers pattern-match rustc AST enums and return string slices or `Cow` values. Width helpers inspect only the relevant first/last line and use Unicode display width. Skip detection walks attribute metadata and recognizes both current and deprecated rustfmt skip annotations.

## Dependencies
The module depends on rustc AST, pretty-printing, span and symbol types, `unicode_width`, rustfmt comment classifiers, configuration, `RewriteContext`, and `Shape`/`Indent` utilities.

## Integration Points
Nearly every formatter subsystem uses this file for consistent modifier text, identifier snippets, attribute filtering, skip detection, and width calculations. It is especially visible in item, expression, type, visitor, and vertical-alignment formatting.

## Risks
Because these helpers are broad, small behavior changes can affect many fixtures. Unicode-width handling must remain display-width based rather than byte-count based. Skip-annotation matching must be conservative to avoid formatting user-marked code. Visibility and extern formatting are sensitive to Rust syntax evolution and rustc AST changes.

## Test/Build Signals
Signals are mostly indirect through rustfmt's formatting fixture suite and compiler build errors when rustc AST enums change. Specific fixtures around skip attributes, visibility, extern ABI, comments, raw strings, and Unicode alignment are most likely to expose regressions.
