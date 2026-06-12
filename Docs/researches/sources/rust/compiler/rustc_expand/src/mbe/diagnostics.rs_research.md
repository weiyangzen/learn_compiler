# Research: sources/rust/compiler/rustc_expand/src/mbe/diagnostics.rs

## Purpose

`mbe/diagnostics.rs` provides detailed diagnostics for macro-by-example matching and transcription failures. It reruns failed macro matches with a tracking parser, selects the best failure location, emits custom `on_unimplemented`-style messages when available, suggests missing commas, improves fragment parse errors, explains doc-comment matching behavior, and labels type/pattern fragment mismatches.

## Important APIs/Data Structures

- `FailedMacro<'a>` distinguishes function-like, attribute, and derive macro matching failures.
- `failed_to_match_macro()` is the main entry point for no-rule-matched diagnostics.
- `CollectTrackerAndEmitter` implements the `Tracker` trait for the slow diagnostic path.
- `BestFailure` records the token, approximate token-stream position, label message, and remaining matcher location for the most useful arm failure.
- `emit_frag_parse_err()` rewrites and annotates parse errors produced after a macro arm transcribes tokens that fail to parse as the requested fragment.
- `annotate_err_with_kind()` labels type and pattern macro calls when the output does not parse as that fragment kind.
- `ExplainDocComment` is a subdiagnostic describing how inner and outer doc comments desugar to `doc` attributes.
- `annotate_doc_comment()` and `parse_failure_msg()` provide supporting diagnostic text.

## Control Flow

When normal macro matching fails, `failed_to_match_macro()` creates a `CollectTrackerAndEmitter` and retries the match through `try_match_macro`, `try_match_macro_attr`, or `try_match_macro_derive`. The retry uses recovery-enabled parsing and records each arm's failure. If recovery unexpectedly succeeds, the diagnostic context must already contain an error.

The tracker records the current matcher before each match location and updates `best_failure` after each failed arm when the new failure progressed farther through the body or matcher. Irrecoverable parser errors are emitted immediately and stored as `result`.

After retry, `failed_to_match_macro()` uses custom diagnostic directives if supplied, otherwise it emits a default message such as unexpected EOF or no rules expected a token. It labels the failing token, labels the macro definition head for local definitions, adds doc-comment explanation when the source snippet is a doc comment, and notes the remaining matcher. If the failure involves invisible delimiters, it explains fragment forwarding restrictions and suggests `:tt` for local macro definitions.

For function-like macros, it also tries a missing-comma recovery. If inserting a comma lets any function macro rule match, it emits a note or machine-applicable comma suggestion.

`emit_frag_parse_err()` handles errors after a macro matched but output did not parse as the desired fragment. It rewrites EOF expression messages, adds invocation or arm labels, tries parsing as statements when an expression was expected to suggest adding a semicolon or braces, and diagnoses unknown `$name` occurrences with suggestions from current or other matcher bindings.

## Dependencies

The file depends on `rustc_ast` tokens/token streams, `rustc_errors` diagnostics and applicability, HIR diagnostic attribute structures for custom directives, parser recovery and token descriptions, parse session/source map APIs, spans, and tracing. Local dependencies include `macro_rules` matching functions and `Tracker`, `macro_parser` result/location types, and `expand::parse_ast_fragment`.

## Integration Points

- `mbe::macro_rules` calls `failed_to_match_macro()` and `emit_frag_parse_err()` during macro_rules expansion.
- `expand.rs` calls `annotate_err_with_kind()` when token-based macro output fails to parse as an AST fragment.
- Custom diagnostic directives from macro attributes feed into `failed_to_match_macro()`.
- Parser recovery behavior affects whether matching failure diagnostics or earlier parser errors are emitted.
- Source map integration provides macro definition head labels, doc comment detection, and comma/semicolon suggestions.

## Risks

- The best-failure heuristic uses approximate positions and in-body ordering; changes in matcher traversal can alter which arm is reported.
- The retry path enables parser recovery, so diagnostics rely on the invariant that a recovered success already emitted an error.
- Missing-comma suggestions are speculative and must only be emitted when a real rule matches after insertion.
- `emit_frag_parse_err()` depends partly on diagnostic message text ending with `, found <eof>`, which is fragile.
- Invisible-delimiter diagnostics encode fragment forwarding policy; changes to macro fragment comparison semantics must update this guidance.
- Doc-comment explanations rely on source snippets beginning with doc-comment prefixes.

## Test/Build Signals

- Macro_rules UI tests for no matching rules, unexpected EOF, missing commas, doc comments in macro input, invisible delimiter forwarding, and custom on-unmatch diagnostics validate this file.
- Tests for macros expanding to statements in expression position validate semicolon/braces suggestions.
- Tests with misspelled metavariables in transcribed output validate binding name suggestions.
- Parser diagnostic output tests can catch fragile EOF-message rewriting.
