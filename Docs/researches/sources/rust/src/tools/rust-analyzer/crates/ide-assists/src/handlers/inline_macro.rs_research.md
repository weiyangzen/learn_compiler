# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/inline_macro.rs

## Purpose
This handler implements `inline_macro`, which replaces one macro invocation with a single-step expansion. It is a local assist for inspecting or simplifying macro output without recursively expanding all nested macro calls.

## Important APIs/Data Structures
- `inline_macro(acc, ctx)` is the sole assist entry point.
- `ctx.find_node_at_offset::<ast::MacroCall>()` identifies the invocation.
- `ctx.sema.to_def` resolves the macro call to a macro expansion file.
- `parse_or_expand`, `expansion_span_map`, and `prettify_macro_expansion` produce source-like expanded syntax.
- `ast::edit::indent` aligns the expansion with the original macro call indentation.

## Control Flow
The handler locates the macro call and resolves it semantically. It captures the target crate ID and macro call range for the assist. The expensive expansion work is intentionally deferred into the assist edit closure, so merely computing available assists does not prettify large expansions.

When invoked, the edit creates a syntax editor anchored at the macro call, parses or expands the macro, obtains the expansion span map, prettifies the expanded syntax for the target crate, indents it to the original call's indent level, and replaces the macro call node.

## Dependencies
The file depends on HIR macro expansion through `ExpandDatabase`, syntax helpers for prettification, AST macro call lookup, AST indentation editing, and the assist framework.

## Integration Points
The assist is registered as `AssistId::refactor_inline("inline_macro")`. It integrates with macro expansion infrastructure and returns one edit in the current file. Tests define local macro_rules fixtures to validate interaction with the assist harness.

## Risks
The test comments note a known behavior where a broken macro invocation may still expand in a way consistent with the recursive macro expansion command. Expansion output can be syntactically context-sensitive, and nested macro calls are deliberately left unexpanded. Large macro expansions are costly, so the code avoids prettification during applicability checks.

## Test/Build Signals
Tests cover target range selection, simple macro arms, unknown and non-macro calls, one-step nested macro expansion, recursive macro output, whitespace handling, and expansion involving `#` token spacing.
