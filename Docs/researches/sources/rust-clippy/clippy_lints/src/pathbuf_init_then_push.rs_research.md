# Research: sources/rust-clippy/clippy_lints/src/pathbuf_init_then_push.rs

## Purpose
Finds a `PathBuf` initialized and immediately followed by `push`, suggesting `PathBuf::from` or `.join()`.

## Important APIs/Data Structures
Defines `PATHBUF_INIT_THEN_PUSH`, `PathbufThenPush`, and `PathbufPushSearcher`. The searcher stores the local ID, initializer, pushed argument, name, type span, and diagnostic span.

## Control Flow
The pass tracks one candidate per block. It records mutable `let` bindings or assignments to `PathBuf`, then checks the following statement for `local.push(arg)`. If found, it constructs a replacement with `PathBuf::from` for string literal `PathBuf::new()` cases or `.join()` otherwise.

## Dependencies
Uses HIR blocks/statements/locals, diagnostic item `PathBuf`, source text extraction, `span_contains_cfg`, snippets, and lint pass state.

## Integration Points
Standalone late lint pass with block, local, expr, stmt, and block-post hooks.

## Risks
Only immediately following push calls are detected. Source text and cfg-span checks can suppress suggestions. `.join()` may introduce cloning as documented.

## Test/Build Signals
Tests should cover `let mut`, assignment, typed lets, `PathBuf::new`, string literal `from`, nonliteral join, cfg spans, intervening statements, and macro exclusions.
