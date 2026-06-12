# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_parens_on_range_literals.rs

## Purpose
Warns when a range bound is a parenthesized literal, such as `(0)..10`, where the parentheses add no meaning.

## Important APIs/data structures
The late lint `NEEDLESS_PARENS_ON_RANGE_LITERALS` uses `higher::Range` to recognize HIR range expressions. `check_for_parens` inspects a bound expression and `snippet_enclosed_in_parenthesis` verifies the source text shape.

## Control flow
`check_expr` converts expressions to `higher::Range`, then checks the optional start and end expressions. The start side skips unsuffixed float literals because `0.0..1.0` parsing can be ambiguous. Literal spans are compared with expression spans to detect parentheses before suggesting the raw literal span.

## Dependencies
Uses rustc HIR literals, rustc AST literal kinds, Clippy `higher` range abstraction, and snippet utilities with applicability tracking.

## Integration points
Runs as a late expression lint and depends on source spans surviving lowering so that literal and enclosing expression spans can be compared.

## Risks
The lint depends on source text beginning and ending with parentheses, so unusual formatting or macro spans can suppress detection. Float range starts are skipped to avoid changing parser interpretation.

## Test/build signals
UI tests should cover inclusive/exclusive/open ranges, start and end literals, suffixed and unsuffixed floats, macro-generated code, and rustfix suggestions.
