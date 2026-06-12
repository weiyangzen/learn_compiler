# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/closure_captures.rs

## Purpose
This file renders closure capture inlay hints, showing which locals a closure captures and by what capture kind.

## Important APIs/Data Structures
The main API is `pub(super) fn hints(...) -> Option<()>` for an `ast::ClosureExpr`. It obtains `ty.as_closure()` from semantic type analysis and iterates `captured_items`. Capture labels are derived from `hir::CaptureKind` and `display_place_source_code`. Each capture segment may link back to the local binding.

## Control Flow
The pass requires `closure_capture_hints`. It resolves the closure type, skips closures with no captures, chooses a hint location after an existing `move` token or before the leading pipe with an inserted `move` label, then appends a parenthesized, comma-separated capture list. Each capture is prefixed with `&`, `&unique`, `&mut`, or nothing for moves. The completed hint is pushed as `InlayKind::ClosureCapture`.

## Dependencies
The file depends on HIR closure capture analysis, `span::Edition` for source-code display, `FamousDefs` for semantic access, and syntax closure nodes. It uses lazy linked locations and forces parse/expand of the source file before mapping binding names.

## Integration Points
The parent inlay hint traversal calls this for closure expressions. It complements type and closure-return hints by explaining capture behavior. Tests mention that related cases also live with `bind_pat`, but this file has its own capture-kind tests.

## Risks
Capture display depends on HIR's capture place source rendering and edition-specific formatting. Macro or expanded sources may fail to map back to a stable local name. Existing `move` closures and implicit-move display use different positions, which can make padding regressions visible.

## Test/Build Signals
Tests cover all capture kinds, async closures, and existing `move` tokens.
