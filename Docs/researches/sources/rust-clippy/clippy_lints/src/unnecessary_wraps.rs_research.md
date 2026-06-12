# Research: sources/rust-clippy/clippy_lints/src/unnecessary_wraps.rs

## Purpose
Defines `UNNECESSARY_WRAPS`, warning on private functions that always return `Some` or `Ok`.

## Important APIs/Data Structures
`UnnecessaryWraps` stores API-breaking policy and uses `find_all_ret_expressions` to collect return rewrites.

## Control Flow
`check_fn` skips exported APIs when configured, closures, trait methods, and trait impls. It identifies `Option` or `Result` return types, verifies every return expression constructs the success wrapper without nested returns, and emits multipart suggestions removing wrappers and changing the signature.

## Dependencies
Uses Clippy config, visibility, HIR function/body analysis, `return_ty`, lang items for `OptionSome` and `ResultOk`, source snippets, and diagnostic builders.

## Integration Points
Registered as a late function lint.

## Risks
Function signatures may be shaped by external protocols despite being private. The lint only handles all-return paths it can rewrite safely and avoids expressions containing `return` inside wrapper arguments.

## Test/Build Signals
Test private/public functions, trait contexts, `Option` and `Result`, unit inner type, mixed `None`/`Err`, early returns, nested returns inside args, exported API config, and suggestion spans.
