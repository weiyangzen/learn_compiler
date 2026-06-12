# Research: sources/rust/compiler/rustc_ast/src/token.rs

## Purpose
This file defines rustc's AST-level token vocabulary and the core predicates that parser, macro expansion, pretty-printing, and diagnostics use to classify tokens. It covers literal token metadata, delimiter metadata, macro fragment kinds, interpolation-aware identifier access, keyword checks, token gluing/splitting, and token-size assertions for hot parser data.

## Important APIs/Data Structures
- `TokenKind` is the central enum for punctuation, delimiters, literals, identifiers, lifetimes, doc comments, invisible delimiters, and EOF.
- `Token` pairs a `TokenKind` with a `Span` and provides parser-facing classification methods such as `can_begin_expr`, `can_begin_pattern`, `can_begin_type`, `can_begin_item`, and literal checks.
- `LitKind` and `Lit` represent lexical literal tokens. The token-level `Integer` kind can later become a semantic float when it has an `f32`/`f64` style suffix.
- `Delimiter`, `InvisibleOrigin`, `DocFragmentKind`, and `CommentKind` encode grouping and documentation-comment metadata used by token streams and attribute conversion.
- `MetaVarKind`, `NonterminalKind`, `NtPatKind`, and `NtExprKind` describe macro fragment specifiers, including edition-sensitive `pat` and `expr` behavior.
- `IdentIsRaw` preserves whether identifiers/lifetimes came from raw syntax and maps into `IdentPrintMode`.

## Control Flow
Parser checks usually start from `Token` methods, which often call `uninterpolate()` so macro-interpolated `NtIdent`/`NtLifetime` behave like normal identifiers/lifetimes. `ident_can_begin_expr` and `ident_can_begin_type` construct temporary identifier tokens to reuse keyword reservation logic. `NonterminalKind::from_symbol` lazily consults the edition closure only for edition-sensitive fragment names. `Token::glue` combines adjacent joint tokens into compound operators or lifetimes, while `TokenKind::break_two_token_op` performs the inverse for two-character operator recovery and token capture.

## Dependencies
The file depends on `rustc_span` for `Span`, `Symbol`, keywords, edition handling, and identifier printing; `rustc_macros` for encoding/hashing derives; and `crate::ast` plus `crate::util::case::Case` for attribute style and case-insensitive recovery.

## Integration Points
`tokenstream.rs` consumes `Delimiter`, `Token`, `TokenKind`, and `Spacing`-sensitive gluing behavior. Parser utilities consume token predicates to decide what syntactic form can start at the current token. Macro expansion uses `MetaVarKind`/`NonterminalKind` to preserve fragment-specific behavior. Literal lowering in `util/literal.rs` converts token literals into semantic AST literals.

## Risks
Token classification is grammar-critical: a small change in `can_begin_*`, keyword reservation, or fragment mapping can alter parse recovery, macro matching, or edition behavior. `glue`/`break_two_token_op` must remain inverse-compatible for token capture and proc-macro spacing. Invisible delimiter skip behavior is intentionally transitional and can affect operator precedence preservation across macro expansion.

## Test/Build Signals
There are no direct unit tests in this file, but compiletest parser, macro, proc-macro, edition, and pretty-printer tests exercise it broadly. The `size_asserts` module guards 64-bit layout for `Lit`, `LitKind`, `Token`, and `TokenKind`, providing an early build signal for accidental hot-path bloat.
