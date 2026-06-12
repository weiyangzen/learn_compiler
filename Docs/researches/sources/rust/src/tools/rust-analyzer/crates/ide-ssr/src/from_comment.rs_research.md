# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/from_comment.rs

## Purpose
This file implements SSR assist discovery from source comments. It lets a comment containing an SSR rule become a ready-to-run `MatchFinder` plus the comment range.

## Important APIs/data structures
The single public API is `ssr_from_comment(db, frange) -> Option<(MatchFinder<'_>, TextRange)>`. It uses `EditionedFileId::current_edition`, `ast::Comment`, `FilePosition`, `FileRange`, `RootDatabase`, and `TextRange`.

## Control flow
The function parses the file for the supplied range, finds a comment token at the range start, strips the comment prefix, parses the remaining text as an `SsrRule`, creates a `MatchFinder` in the comment's file/offset context with no range restriction, adds the rule, and returns the finder with the comment syntax range. Any failure returns `None`, making invalid comments simply not offer the assist.

## Dependencies
This module depends on `ide_db` file IDs and database types, `syntax` AST comment/token APIs, and the local `MatchFinder` and SSR rule parsing implementation from `lib.rs`/`parsing.rs`.

## Integration points
The IDE assist that offers structural replace from comments uses this function as its parser and setup hook. It integrates comment location with semantic resolution scope, so paths in the comment are interpreted as if written at the comment position.

## Risks
Only the token at the range start is considered; unusual selections inside or around comments may not trigger. Prefix stripping assumes `comment.prefix()` is always present in `comment.text()`. Invalid SSR syntax, failed resolution scope creation, or failed rule resolution all collapse to `None`, so diagnostics for malformed comment rules are not surfaced here.

## Test/build signals
Behavior is covered indirectly by SSR assist tests outside this file and by rule parsing tests. Compilation verifies edition/file-id APIs and `MatchFinder::in_context` integration.
