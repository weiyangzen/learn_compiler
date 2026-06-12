# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/implicit_drop.rs

## Purpose

This file implements implicit drop inlay hints. It uses MIR terminators to show where local values with meaningful destructors are dropped.

## Important APIs/Data Structures

- `hints` is the entry point for `ast::Fn`.
- `hir::Body::with_source_map` and `mir_body` provide HIR/MIR plus source mapping.
- `TerminatorKind::Drop` identifies MIR drop sites.
- `MirSpan` variants map drop terminators back to expressions, patterns, bindings, self parameters, or unknown spans.
- `nearest_token_after_node` helps place expression drop hints after a nearby semicolon.

## Control Flow

The function exits unless `implicit_drop_hints` is enabled and the function resolves to a body with MIR. It builds a local-to-binding map and iterates basic blocks. Only `Drop` terminators for simple places are considered, and only locals whose type is an ADT are shown. Temporaries and projected places are skipped.

For each drop, the terminator span is mapped back to source syntax, rejecting macro files and unknown spans. Block expression drops attach to the closing brace; other expression drops prefer a nearby semicolon. The binding name is retrieved from the HIR body, synthetic desugared names are skipped, and the hint label becomes `drop(name)` with a lazy link to the binding pattern.

## Dependencies

The module depends on HIR database and MIR types, `FamousDefs`, `FileRange`, `syntax` AST matching, `ToSmolStr`, and crate-local inlay hint structures.

## Integration Points

The main inlay traversal calls this on function items. It is one of the more semantic inlay features because it uses MIR rather than only AST and type inference. Hints use `InlayKind::Drop`.

## Risks

MIR spans may point into macros or desugared code, so the implementation aggressively skips those cases. The ADT-only filter avoids noise for copy-like primitives but may also hide drops for non-ADT types with meaningful semantics if such cases arise. Drop hints for `?` are acknowledged in tests as potentially noisy.

## Test/Build Signals

Tests cover a basic return and function-exit drop, no hints for copy types and mutable references, `?` operator behavior, `if let` scoping, and macro-call suppression. Successful build depends on MIR APIs staying stable.
