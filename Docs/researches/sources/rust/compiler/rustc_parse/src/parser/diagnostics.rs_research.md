# Research: sources/rust/compiler/rustc_parse/src/parser/diagnostics.rs

## Purpose

This file contains parser diagnostic and recovery logic. It turns unexpected tokens and common syntax mistakes into structured diagnostics, suggestions, and recoverable placeholder AST nodes so parsing can continue. It covers identifiers, semicolons, generics, turbofish syntax, comparisons, await/use mistakes, function parameters, const generics, patterns, conflict markers, and many other parser recovery cases.

## Important APIs and Data Structures

- `dummy_arg` creates an error-typed placeholder `Param`.
- `RecoverQPath` abstracts recovery from bad qualified paths across `Ty`, `Pat`, `Expr`, and boxed variants.
- `ConsumeClosingDelim` controls whether `consume_block` consumes the closing delimiter.
- `AttemptLocalParseRecovery` tells callers whether local recovery should be attempted.
- `IncDecRecovery`, `IncOrDec`, `UnaryFixity`, and `IsStandalone` model C-style increment/decrement recovery.
- `SnapshotParser` wraps a cloned `Parser` for speculative parsing without duplicate drop-time diagnostics.
- `MultiSugg` groups multipart suggestion data.
- Key parser methods include `expected_ident_found`, `expected_one_of_not_found`, `unexpected_err`, `expect_semi`, `recover_stmt`, `consume_block`, `expected_expression_found`, `recover_const_arg`, `recover_colon_colon_in_pat_typo`, and `recover_vcs_conflict_marker`.

## Control Flow

The file extends `Parser` with many targeted recovery paths. The general unexpected-token path flows through `expected_one_of_not_found`: it records expected token types, special-cases missing semicolons and typo tokens, builds a diagnostic from expected versus actual token descriptions, adds context-specific suggestions, labels spans based on same-line or multiline layout, checks raw-string terminator mistakes, and finally checks for misspelled keywords if no better suggestions exist.

Identifier recovery in `expected_ident_found` handles doc comments where identifiers were expected, raw identifiers for keywords, accidental commas before identifiers, identifiers that start with numbers, and misplaced generic parameters after item keywords. It can either return a recovered identifier or return the diagnostic.

Expression and type recovery includes struct-literal bodies without paths, closure bodies missing braces, extra angle brackets after generic arguments, missing turbofish angle brackets, mistyped turbofish with multiple type parameters, chained comparisons, ambiguous `+` in types, Swift-style `Ty?`, ternary-like `? :`, invalid type-plus bounds, bad associated-item qpaths, incorrect await syntaxes, deprecated `try!`, and `future.await()` method-call syntax.

Statement and delimiter recovery includes `expect_semi`, colon-as-semicolon recovery, generic sequence parse recovery, `recover_stmt_` token skipping with brace/bracket depth, and `consume_block` for balanced delimiter skipping. These methods are designed to stop at likely statement or block boundaries to reduce cascaded diagnostics.

Parameter and pattern recovery handles doc comments or attributes on parameter types, parameters without types, C-style parameter declarations, bad `self` placement, method parameter patterns without bodies, duplicate recovered parameter names, unexpected commas in top-level patterns, `:` versus `::` typos in patterns, unsupported pattern type ascription, and unexpected block labels.

Const-generic recovery detects accidental const parameter declarations in generic arguments, old pre-RFC const generic syntax, unbraced const arguments, associated type `==` mistakes, `foo::var:A` path separator typos, and unbraced const expressions whose first token can also begin a type.

Conflict-marker recovery detects VCS conflict marker lines at column zero, consumes the full conflict region including optional diff3 markers, and emits a fatal diagnostic with labels explaining each region.

## Dependencies

- `rustc_ast` supplies AST node types, token types, expression/type/pattern kinds, generic argument structures, and constructors used in recovered nodes.
- `rustc_ast_pretty::pprust` formats tokens and expressions for diagnostics.
- `rustc_errors` supplies `Diag`, `PResult`, `ErrorGuaranteed`, `Applicability`, suggestions, subdiagnostics, and pluralization.
- `rustc_span` provides spans, symbols, keywords, snippets, and edition-aware logic.
- Parser modules provide `Parser`, `PathStyle`, `Restrictions`, `SeqSep`, `TokenType`, `FnContext`, `InnerAttrPolicy`, and item/pattern helpers.
- `crate::errors` supplies the structured diagnostics emitted throughout this file.

## Integration Points

Almost every parser module calls into this file when a local parse fails or when a known syntax trap is detected. It depends on core parser state such as `token`, `prev_token`, expected-token sets, recovery permissions, source snippets, parser snapshots, and AST construction helpers. It also integrates with attribute parsing for parameter and expression attribute diagnostics, generic parsing for turbofish and const-argument recovery, and source-map services for precise suggestions.

## Risks

- Many recoveries use speculative parser snapshots. Failing to restore snapshots or cancel speculative diagnostics can corrupt parse state or duplicate errors.
- Recovery often emits placeholder AST nodes with `ErrorGuaranteed`; downstream phases rely on those placeholders to avoid cascaded semantic errors.
- Heuristics must balance helpful suggestions against false positives, especially turbofish versus comparison parsing, ternary detection, const generic braces, and `:` versus `::` pattern recovery.
- Token skipping in `recover_stmt_`, `consume_block`, and `consume_tts` is approximate around macros and malformed delimiter nesting.
- Suggestion applicability must stay conservative where snippets, precedence, or recovered parse shape are uncertain.

## Test and Build Signals

There are no inline unit tests in this file. Build coverage is broad because parser modules depend on these methods and on every structured diagnostic type imported from `crate::errors`. UI tests are the primary signal and should cover expected-token diagnostics, raw identifiers, missing semicolons, raw string terminator errors, closure and struct-literal recovery, turbofish mistakes, chained comparisons, invalid await/use forms, function parameter mistakes, const generic recovery, pattern comma and colon typos, conflict markers, VCS diff3 markers, and diagnostic snapshot paths that must not emit duplicate errors.
