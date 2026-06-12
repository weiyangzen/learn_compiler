# Research: sources/rust/src/tools/rust-analyzer/crates/mbe/src/expander/transcriber.rs

## Purpose
This file expands a macro RHS template using bindings produced by the matcher. It interpolates metavariables, expands repetitions, applies span marking, handles metavariable expressions such as `${count}` and `${concat}`, and produces a `tt::TopSubtree` for downstream parsing or lowering.

## Important APIs and data structures
- `transcribe(template, bindings, marker, call_site) -> ExpandResult<tt::TopSubtree>` is the entry point.
- `ExpandCtx` holds the shared `Bindings`, active repetition `NestingState`s, and call-site span.
- `NestingState` tracks repetition index, whether a binding was hit, and whether a repeated binding is exhausted.
- `Bindings::get_fragment` resolves a binding through the current nesting stack and manufactures recovery tokens for missing fragments.
- `expand_subtree`, `expand_var`, and `expand_repeat` implement literal emission, metavariable interpolation, and repetition iteration.
- `fix_up_and_push_path_tt` inserts `::` before generic argument lists when a path fragment moves into expression context.
- `count` implements `${count(name, depth)}` by recursively counting nested bindings.

## Control flow
`transcribe` creates an invisible top-level builder and calls `expand_subtree`. Each `Op` in the template emits literal tokens, recursively expands subtrees, fetches variable fragments, repeats nested templates, or evaluates a metavariable expression. Repetition expansion pushes a new `NestingState`, repeatedly expands the body, advances the index, optionally emits a separator, and stops when a binding reports `at_end` or the body did not hit a binding. The final extra separator/body round is removed using builder restore points.

## Dependencies
The module depends on `tt::TopSubtreeBuilder` for output construction, `span::Span` and `Edition` for hygiene and keyword detection, `intern::Symbol` and `sym` for identifiers, `rustc_lexer` for `${concat}` identifier validation, and local binding/fragment types from the expander.

## Integration points
The matcher's `Bindings` are the primary input. Macro expansion callers provide a `marker` closure that rewrites spans for hygiene. Parser/lowering integration depends on fragment-specific output choices: raw token fragments strip invisible delimiters, expression fragments may be parenthesized, and path fragments may receive `::` fixups.

## Risks
Repetition termination is intentionally guarded by a hard `65536` limit, indicating known potential divergence. `${len}` is currently stubbed to `0`, so features using it are incomplete. Error handling keeps only the first error in several paths. Parenthesizing expression fragments is a compatibility-sensitive area, especially for negative literals and invisible delimiters. `${concat}` validates identifiers but has simplified escaping and no fully fleshed-out repetition support.

## Test/build signals
`mbe/src/tests.rs` covers token mapping, negative literal transcription, edition-sensitive expressions, and recovery output. Additional confidence should come from macro expansion tests in rust-analyzer's higher-level crates because transcription output must parse back into syntax successfully.
