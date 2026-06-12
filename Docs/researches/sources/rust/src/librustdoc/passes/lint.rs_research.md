# Research: sources/rust/src/librustdoc/passes/lint.rs

## Purpose

This pass consolidates several documentation-content lints into one crate walk. It cheaply scans doc text to decide which specialized lint modules need to run for each item.

## Important APIs and Data Structures

- `RUN_LINTS` is the pass descriptor.
- Submodules include `bare_urls`, `check_code_block_syntax`, `html_tags`, `redundant_explicit_links`, and `unescaped_backticks`.
- `Linter` holds mutable `DocContext` and implements `DocVisitor`.
- `run_lints` constructs the visitor and returns the crate unchanged.

## Control Flow

For each local item with a HIR ID, `visit_item` obtains the item's documentation string. It performs inexpensive substring checks: link-looking text triggers bare URL and redundant explicit link linting, code-looking text triggers code block syntax and unescaped backtick linting, and angle brackets trigger HTML tag linting. It then recursively visits child items.

## Dependencies

The pass depends on `clean` items, `DocContext`, `DocVisitor`, and its sibling lint modules. It uses `DocContext::as_local_hir_id` to skip non-local items before emitting compiler lints.

## Integration Points

- `lint.rs` declares the lint definitions emitted by the submodules.
- The pass is part of rustdoc's cleaning/pass pipeline and runs before rendering.
- Specialized modules use the same item docs and HIR IDs to report precise diagnostics.

## Risks

The prefiltering is intentionally heuristic. If a lint's trigger syntax expands, this pass must update its cheap checks or the lint may silently skip relevant docs. Non-local items are skipped entirely, matching rustdoc's policy but limiting diagnostics for inlined external docs.

## Test and Build Signals

Rustdoc UI lint tests for bare URLs, redundant explicit links, code block syntax, unescaped backticks, and invalid HTML tags should catch missed or spurious diagnostics. Build failures catch submodule API changes.
