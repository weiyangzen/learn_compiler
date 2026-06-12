# Research: sources/rust/compiler/rustc_parse/src/parser/mod.rs

## Purpose

`mod.rs` is the core parser module for `rustc_parse::parser`. It declares the parser submodules, re-exports selected parser-facing APIs, defines the `Parser<'a>` state machine, and provides shared token, lookahead, delimiter, sequence, visibility, ABI, restriction, recovery, and nonterminal result utilities used by the grammar-specific files.

The file is not a complete grammar on its own. Instead, it supplies the common mechanics that item, expression, pattern, path, statement, type, attribute, and nonterminal parsers build on: current/previous token state, `TokenCursor` movement, expected-token diagnostics, speculative lookahead, metavariable reparsing, parsing restrictions, token capture support, and helper parsers for common syntactic fragments.

## Important APIs and Data Structures

- Module declarations: `attr`, `attr_wrapper`, `diagnostics`, `expr`, `generics`, `item`, `nonterminal`, `pat`, `path`, `stmt`, `token_type`, `ty`, plus public builtin macro parsers `asm` and `cfg_select`.
- Re-exports: `AttemptLocalParseRecovery`, `LetChainsPolicy`, pattern recovery enums, `PathStyle`, and token expectation types.
- `Restrictions` is a bitflag set that changes parser behavior while parsing expressions/patterns. Flags include `STMT_EXPR`, `NO_STRUCT_LITERAL`, `CONST_EXPR`, `ALLOW_LET`, `IN_IF_GUARD`, and `IS_PAT`.
- `SemiColonMode` and `BlockMode` are internal sequence/block parsing controls.
- `ForceCollect` controls whether token collection is required for an AST node even without attributes.
- `AllowConstBlockItems` controls whether `const { ... }` can be parsed as an item-level const block shorthand.
- `Recovery` toggles eager parser recovery; macro argument reparsing can set it to `Forbidden`.
- `Parser<'a>` stores `ParseSess`, current and previous tokens, token spacing, token cursor, expected-token set, token capture state, restriction flags, angle-bracket accounting, recovery state, subparser identity, closure recovery spans, and function-body missing-semicolon state.
- `CaptureState` tracks whether token capture is active, parser replacements, inner attribute ranges, and seen attributes.
- `SeqSep`, `FollowedByType`, and `Trailing` describe list separators, context-sensitive visibility parsing, and whether a parsed sequence ended with a trailing separator.
- `ParseNtResult` is the parser-side representation of captured macro nonterminal fragments: token tree, ident, lifetime, item, block, statement, pattern, expression, literal, type, meta item, path, visibility, or guard.

## Control Flow

Parser construction starts with `Parser::new`, which initializes a `TokenCursor` over a `TokenStream`, sets capture state defaults, calls `bump()` to load the first token, and resets `num_bump_calls` to zero for clearer token-position accounting.

Token consumption centers on `bump`, `bump_with`, and `inlined_bump_with`. `bump` obtains the next cursor token, increments the approximate token stream position, clears unglued-token state, fixes dummy spans for diagnostics, asserts skipped invisible delimiters are not exposed, and installs the new current token while moving the previous token. `inlined_bump_with` also clears expected token types after every successful advance.

Token matching flows through `check`, `eat`, `expect`, `expect_one_of`, and keyword variants. `check`/`eat` add expectations for diagnostics when tokens are absent, while `*_noexpect` variants avoid polluting suggestions. `expect_one_of` is the central error path and protects against repeated unexpected-token loops with `last_unexpected_token_span`.

Lookahead is provided by `look_ahead` and `tree_look_ahead`. `look_ahead(1)` has a fast path over the current token cursor and delimiter stack; longer lookahead clones the cursor. `tree_look_ahead` looks by token-tree units and is used when metavariable-expanded invisible-delimited sequences must count as one tree.

Metavariable reparsing is handled by `eat_metavar_seq` and `eat_metavar_seq_with_matcher`. If the current token is an invisible metavariable delimiter of the requested kind, the parser bumps into it, disables recovery, reparses with the supplied parser function, and requires the matching invisible close delimiter before returning the result.

Sequence parsing is centralized in `parse_seq_to_before_tokens`, `parse_seq_to_before_end`, `parse_seq_to_end`, `parse_unspanned_seq`, `parse_delim_comma_seq`, and `parse_paren_comma_seq`. These helpers parse separated lists, track trailing separators, recover missing separators by speculative element parsing, and include special closure-body recovery when semicolons suggest missing braces.

Common fragment parsers include `parse_safety`, `parse_constness`, `parse_coroutine_kind`, `parse_mutability`, `parse_byref`, `parse_field_name`, `parse_delim_args`, `parse_attr_args`, `parse_token_tree`, `parse_tokens`, `parse_visibility`, `parse_impl_restriction`, `parse_extern`, and `parse_abi`.

`parse_token_tree` either returns the current delimited tree and advances past it, or returns the current token as a token tree. It has a performance shortcut: when token capture is off, it skips an entire delimited sequence instead of bumping every inner token.

## Dependencies

The file depends on `rustc_ast` token, tokenstream, AST, and utility types; `rustc_session::parse::ParseSess`; `rustc_span` identifiers, spans, symbols, and keywords; `rustc_errors` diagnostics; `rustc_index::interval::IntervalSet`; `rustc_data_structures::fx::FxHashMap`; `thin_vec`; and `tracing`.

It imports local error definitions from `crate::errors` and token expectation constructors through `crate::exp`. It depends on sibling modules for specialized grammar but also exposes shared helpers to them through the `Parser<'a>` impl.

The `maybe_recover_from_interpolated_ty_qpath!` macro is exported and depends on type parsing/recovery methods supplied by `ty.rs` and related path recovery code, while using core parser functions from this file.

## Integration Points

All grammar-specific parser modules share the `Parser<'a>` state and helper methods defined here. `item.rs` uses visibility, constness, safety, extern ABI parsing, item-list sequences, token collection, lookahead, token-tree parsing, and missing-semicolon recovery. `nonterminal.rs` uses nonterminal result types, token-tree parsing, token collection without attrs, and grammar fragment parsers.

Macro expansion integration is visible in three places: invisible metavariable delimiters, `ParseNtResult`, and token capture. `eat_metavar_seq` reparses macro-pasted fragments; `ParseNtResult` stores parsed macro captures; `collect_tokens_no_attrs` and sibling token collection logic ensure parsed AST fragments can preserve their original token stream when later consumed by macros or tools.

Diagnostics integration uses `expected_token_types` and `TokenType` sets. Parser helpers deliberately record expected tokens during failed checks so later errors can report a useful set of expected alternatives.

Rustfmt and builtin macro crates rely on some public parser APIs and modules, as noted by comments around re-exports and public functions such as `parse_visibility`, `eat_keyword`, `eat_keyword_noexpect`, and builtin macro parser modules.

## Risks

The `Parser<'a>` struct is performance-sensitive and size-checked on common 64-bit architectures. Adding fields or changing hot-path behavior in `bump`, `look_ahead`, token matching, or token-tree parsing can affect compile-time performance.

Expected-token tracking is subtle. Using `check` where `check_noexpect` is intended can degrade diagnostics with noisy suggestions; using `*_noexpect` where normal checks are needed can make errors less informative.

Invisible delimiter and metavariable handling must stay consistent. Incorrect recovery during `eat_metavar_seq`, missing close-delimiter checks, or wrong lookahead through invisible delimiters can break macro expansion and cause delayed bugs.

Ungluing compound tokens in `break_and_eat` interacts with token capture through `break_last_token`. Changes here can alter captured token streams for generic arguments and operator-like tokens, especially around `>>`, `>>=`, and nested generic parsing.

Sequence recovery is shared across many grammar productions. A local change to missing-separator recovery, closure-body recovery, or delimiter handling can produce broad diagnostic and AST-shape changes across expressions, patterns, types, fields, and item lists.

## Test and Build Signals

Core build signals include compiling `rustc_parse` and running parser unit tests under `parser/tests.rs` and tokenstream tests declared from this module. Because this module is central, broad parser UI tests are also needed for confidence.

Regression tests should cover token lookahead across delimiters, metavariable reparsing, token-tree parsing with and without capture, visibility restrictions, ABI parsing, sequence recovery, operator ungluing in generics/types, and diagnostics based on expected-token sets.

Performance signals matter for this file. Changes to `Parser` size, `bump`, `look_ahead`, and token-tree skipping should be checked against compile-time benchmarks or at least reviewed with the existing static size assertion and hot-path comments in mind.
