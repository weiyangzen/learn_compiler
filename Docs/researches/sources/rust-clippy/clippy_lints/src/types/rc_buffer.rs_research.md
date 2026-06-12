# Research: sources/rust-clippy/clippy_lints/src/types/rc_buffer.rs

## Purpose
Implements `RC_BUFFER`, warning on `Rc<T>` or `Arc<T>` where `T` is a mutable buffer type better stored as a borrowed DST.

## Important APIs/Data Structures
`check` handles outer shared ownership; `match_buffer_type` maps buffer types to suggested alternatives.

## Control Flow
The check recognizes `Rc`/`Arc`, extracts the generic type, maps `String`, `Vec<T>`, `OsString`, and `PathBuf` to `str`, `[T]`, `OsStr`, and `Path`, then suggests replacing the inner type.

## Dependencies
Uses diagnostic item lookup, `qpath_generic_tys`, snippet-with-applicability, HIR type paths, and `span_lint_and_then`.

## Integration Points
Dispatched by `types/mod.rs` in path type traversal when type-changing suggestions are allowed.

## Risks
Some code intentionally mutates through unique `Rc`/`Arc` before cloning; the lint cannot inspect ownership lifecycle.

## Test/Build Signals
UI tests should cover `Rc<String>`, `Arc<Vec<T>>`, OS/path buffers, non-buffer inner types, generic snippets, and visibility gating.
