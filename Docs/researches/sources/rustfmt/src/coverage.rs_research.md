# Research: sources/rustfmt/src/coverage.rs

## Purpose
`coverage.rs` transforms missing/unformatted snippets for rustfmt coverage output. In coverage mode, it masks non-whitespace characters so output can show shape and extent without exposing exact source content.

## Important APIs/data structures
`transform_missing_snippet(config, string)` returns a borrowed `Cow<str>` for normal emit modes and an owned transformed string for `EmitMode::Coverage`. `replace_chars` maps every non-whitespace character to `X` and preserves whitespace.

## Control flow
The only branch checks `config.emit_mode()`. Coverage mode calls `replace_chars`; all other modes return the original string through `Cow::from`.

## Dependencies
The file depends on `Config`, `EmitMode`, and `std::borrow::Cow`.

## Integration points
Formatting/reporting code can call this before displaying snippets that were not formatted. It is tied to the hidden/generated config getter for emit mode.

## Risks
The transformation is character-based, not width-based, so multi-byte or wide Unicode characters become a single `X`. That is appropriate for masking but may not preserve visual columns for all inputs. There are no inline tests for this file.

## Test/build signals
No local tests are present. Coverage-mode CLI or emitter tests should verify that whitespace is preserved and non-whitespace is masked only in `EmitMode::Coverage`.
