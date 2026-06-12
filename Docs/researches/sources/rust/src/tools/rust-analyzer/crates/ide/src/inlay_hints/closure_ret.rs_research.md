# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/closure_ret.rs

## Purpose
This file implements closure return type inlay hints. It shows inferred closure return types after the parameter list and can offer edits to insert explicit return types.

## Important APIs/Data Structures
The entry point is `pub(super) fn hints(...) -> Option<()>`. It uses `ClosureReturnTypeHints` configuration, `closure_has_block_body`, `label_of_ty`, and `ty_to_text_edit`. It resolves closure callable type through `ty.as_callable(sema.db)` and renders the callable return type.

## Control Flow
The pass exits when closure return hints are disabled, when an explicit return type already exists, or when `WithBlock` is configured for a non-block closure. It descends into attributes, resolves the adjusted closure type, extracts the callable return type, skips unit returns when no arrow is present, and renders a label. For expression-body closures, the lazy edit can also wrap the body in braces before inserting `-> Ty`.

## Dependencies
The file depends on HIR type/callable analysis, `FamousDefs` for rendering context, text edit building from `ide_db`, and syntax closure APIs.

## Integration Points
The parent inlay hint traversal invokes this for closure expressions. It shares type rendering and edit insertion logic with binding type hints and emits `InlayKind::Type`.

## Risks
Editing expression-body closures requires coordinated insertion of braces and return type text; incorrect ranges can alter closure semantics. Adjusted callable types may differ from original syntax under coercions or attributes. Unit return suppression is intentionally conditional on whether the arrow is absent.

## Test/Build Signals
The inline test checks closure return hints for block and non-block bodies; additional related coverage is noted in the `bind_pat` test module.
