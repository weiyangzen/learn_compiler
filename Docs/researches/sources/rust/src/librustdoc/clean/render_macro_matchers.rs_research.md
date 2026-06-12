# Research: sources/rust/src/librustdoc/clean/render_macro_matchers.rs

## Purpose

`render_macro_matchers.rs` renders a macro matcher token tree into text suitable for rustdoc item declarations. Its goal is to preserve the user's original matcher spelling when possible and otherwise produce a stable, readable pretty-printed fallback.

The module exists because macro matchers can come from real source snippets or from macro expansion. Source-backed matchers should display exactly as written, while generated or otherwise unavailable snippets need formatting from token trees.

## Important APIs and Data Structures

The public API within the `clean` module is `render_macro_matcher(tcx, matcher) -> String`. It receives a `TyCtxt` for source-map access and a `TokenTree` representing the matcher.

`snippet_equal_to_token` is the source-preservation guard. It asks the source map for the span snippet, reparses that snippet as a single token tree with `rustc_parse::new_parser_from_source_str`, and compares it to the original with `eq_unspanned`. Only exact unspanned token equivalence is accepted.

`print_tt` renders an individual `TokenTree`, either a token via `Printer::token_to_string` or a delimited token stream using delimiter open/close token kinds. Brace-delimited trees receive inner spacing.

`print_tts` renders a `TokenStream` using a small state machine that decides where whitespace belongs. The state machine recognizes macro-specific token patterns such as `$ident:fragment`, `$(` repetitions, repetition separators, attributes (`#[]`/`#![]`), identifiers before call/index delimiters, punctuation, and doc comments.

`usually_needs_space_between_keyword_and_open_delim` classifies keyword/open-delimiter adjacency. It avoids spaces for expression-like keywords and syntactic forms such as `Self(...)`, `fn()`, `pub(crate)`, and `.await()`, while retaining spaces for cases like `if (...)`, `for (...)`, `impl [...]`, and `type T = dyn (...)`.

## Control Flow

`render_macro_matcher` first tries `snippet_equal_to_token`. If the original snippet is available, reparses cleanly, consists of exactly one token tree, and matches the input token tree ignoring spans, that snippet is returned directly.

If snippet preservation fails, the function creates a `rustc_ast_pretty` printer. It wraps the matcher in parentheses, opens pretty-printing boxes to allow line wrapping, prints either the contents of a delimited matcher or the unexpected raw token, then closes the boxes and returns the printer output.

The fallback printing path is recursive. `print_tts` walks the token stream, computes whether a space is needed before each token tree based on the previous state and the next token kind, prints the token tree through `print_tt`, then records the next state.

Doc comments get a hard line break after printing. Delimited token trees preserve their delimiters and recursively print nested token streams.

## Dependencies

This module depends on compiler token APIs from `rustc_ast::token` and `rustc_ast::tokenstream`, the pretty-printer from `rustc_ast_pretty::pprust`, parsing APIs from `rustc_parse`, and source spans/source maps through `TyCtxt` and `Span`.

It also depends on keyword and identifier classification from `rustc_span::symbol` and `Ident::is_used_keyword`/`is_unused_keyword`.

## Integration Points

The renderer is a private support module under `clean`; macro cleaning and display utilities use it to produce the visible matcher portion of macro declarations.

Its output feeds rustdoc declaration rendering, so whitespace decisions affect doctest snapshots, HTML source-like declarations, and any downstream consumers comparing rendered macro signatures.

The source-map round trip integrates with macro expansion hygiene. If a matcher span points at expansion text rather than real user source, reparsing and unspanned comparison prevent rustdoc from displaying misleading snippets.

## Risks

Whitespace formatting is heuristic. Macro token syntax has many edge cases, and incorrect state transitions can produce confusing or syntactically misleading matcher display.

The snippet-preservation path assumes reparsing as a single token tree is sufficient. If source snippets include surrounding context or parser behavior changes, valid original snippets may be rejected and fallback formatting will change output.

The keyword spacing table requires maintenance as Rust syntax evolves. New keywords or delimiter-adjacent constructs could need explicit handling.

Unexpected non-delimited matchers are printed wrapped in parentheses, even though such input should have failed compilation. This defensive path may hide upstream assumptions if it ever becomes reachable.

## Test and Build Signals

There are no tests in this file. Practical coverage comes from rustdoc UI tests and macro rendering snapshot tests elsewhere in the Rust repository.

Useful signals include stable rendered macro declarations, no parser diagnostics escaping from `snippet_equal_to_token` because parse errors are cancelled, and successful rustdoc builds for macro-heavy crates containing nested repetitions, attributes, doc comments, and generated macro definitions.

