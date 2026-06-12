# Research: sources/rust/compiler/rustc_parse/src/parser/attr_wrapper.rs

## Purpose

This file implements the parser-side wrapper and token-capture machinery for attributes. Its main job is to prevent parsed outer attributes from being attached to AST nodes without also considering whether the node's original tokens must be captured for cfg expansion, cfg_attr processing, custom attributes, and proc macros.

## Important APIs and Data Structures

- `CollectPos` snapshots the token, spacing, token cursor, and bump-call count at a collection start.
- `UsePreAttrPos` tells `collect_tokens` whether captured tokens should start before outer attributes.
- `AttrWrapper` contains an `AttrVec` and optional start token position. Its fields are private to force controlled access.
- `AttrWrapper::new`, `empty`, `is_empty`, `prepend_to_nt_inner`, and `take_for_recovery` are the allowed operations.
- `has_cfg_or_cfg_attr(attrs)` detects literal `cfg` or `cfg_attr` builtins.
- `Parser::collect_pos` creates a `CollectPos`.
- `Parser::collect_tokens` is the central token-capture API for AST nodes implementing `HasAttrs + HasTokens`.
- `needs_tokens(attrs)` decides whether attributes require token preservation.

## Control Flow

`collect_tokens` first computes whether collection might be needed based on forced collection, outer attributes needing tokens, the target supporting custom inner attributes, or possible cfg capture mode. If not needed, it invokes the parsing callback and returns the AST result directly.

When collection may be needed, it records the current collection position, tracks whether outer attributes exist, marks parser capture state as `Capturing::Yes`, invokes the parsing callback with the unwrapped `AttrVec`, and restores the previous capture state. It then filters already-seen attributes to avoid duplicate processing from nested collection calls.

The function distinguishes possible capture from definite capture. Definite capture requires `capture_cfg`, an outer capture context, and actual `cfg` or `cfg_attr` attributes on the returned node. It then rechecks collection needs with complete outer-plus-inner attribute information.

If collection proceeds, it may replace the start position with the caller-provided pre-attribute position, computes the parser range including trailing tokens and broken final tokens, collects replacement ranges for nested attr targets and inner attributes, and builds a pending `LazyAttrTokenStream`. In definite cfg capture mode, it registers an `AttrsTarget` replacement spanning the whole attributed node. If the returned node can hold tokens and has none, it stores the lazy stream there.

## Dependencies

- `rustc_ast::tokenstream::{LazyAttrTokenStream, AttrsTarget, NodeRange, ParserRange, TokenCursor}` supplies lazy token capture and replacement types.
- `rustc_ast::{AttrVec, Attribute, HasAttrs, HasTokens}` defines the AST contracts.
- `rustc_data_structures::fx::FxHashSet` tracks seen attributes.
- `rustc_session::parse::ParseSess` is used for delayed-bug diagnostics.
- `thin_vec::ThinVec` stores node replacements.
- Parser state fields such as `capture_cfg`, `capture_state`, `break_last_token`, `num_bump_calls`, `token_cursor`, and `token_spacing` are manipulated here.

## Integration Points

`parse_outer_attributes` returns `AttrWrapper`, and most AST node parsers must pass it into `collect_tokens`. `parse_inner_attributes` records inner attribute parser ranges only while `collect_tokens` has capture enabled. `cfg_select.rs` uses `take_for_recovery` to intentionally extract attributes for diagnostics while producing a delayed bug if no error follows. Lazy token streams created here are later used for proc macro input and eager cfg expansion of attributed targets.

## Risks

- This module guards a subtle invariant: attributes and their target tokens must stay aligned. Bypassing `collect_tokens` can break macro expansion or cfg evaluation.
- Nested `collect_tokens` calls require correct handling of seen attributes and parser replacements. A small range error can duplicate, delete, or misorder tokens.
- `break_last_token` support is constrained to at most two breaks and cannot be combined with trailing-token capture.
- Definite cfg capture depends on literal attribute names; if builtin attribute resolution changed, `has_cfg_or_cfg_attr` assumptions would need review.
- `take_for_recovery` deliberately emits a delayed bug because it is only valid when a real diagnostic is produced later.

## Test and Build Signals

There are no local tests. Build signals include trait compatibility with `HasAttrs` and `HasTokens` and tokenstream range types. Tests should cover custom attributes, derive/proc-macro token preservation, nested items with outer and inner attributes, `cfg` and `cfg_attr` eager capture, parser replacement ranges, broken `>>` token capture, and recovery paths that call `take_for_recovery`.
