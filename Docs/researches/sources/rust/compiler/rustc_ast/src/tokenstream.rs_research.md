# Research: sources/rust/compiler/rustc_ast/src/tokenstream.rs

## Purpose
This file implements structured token streams used before and around AST construction. It represents token trees, delimited groups, lazy attribute-token capture, conversion between attribute-aware and plain streams, doc-comment desugaring, stream mutation/gluing, and cursors that flatten token trees back into parser tokens.

## Important APIs/Data Structures
- `TokenTree` is either a token plus `Spacing` or a `Delimited` group with `DelimSpan`, `DelimSpacing`, `Delimiter`, and nested `TokenStream`.
- `TokenStream` wraps `Arc<Vec<TokenTree>>` and provides construction, iteration, push/glue, doc-comment desugaring, comma-suggestion generation, and stable hashing.
- `LazyAttrTokenStream` defers materializing `AttrTokenStream` until an AST node's tokens are actually needed.
- `ParserRange`, `NodeRange`, `ParserReplacement`, and `NodeReplacement` track token capture ranges for cfg/cfg_attr replacements and inner-attribute deletion.
- `AttrTokenStream`, `AttrTokenTree`, and `AttrsTarget` preserve attributes plus the captured tokens for their target node.
- `Spacing` distinguishes `Alone`, `Joint`, and `JointHidden` so compiler-created streams retain pretty-printing and proc-macro spacing semantics.
- `TokenTreeCursor` and `TokenCursor` traverse trees and emit a linear `(Token, Spacing)` sequence.

## Control Flow
Lazy capture starts as `LazyAttrTokenStreamInner::Pending`, storing the start token, cursor snapshot, call count, broken-token count, and replacement ranges. Materialization replays cursor output into `FlatToken`s, applies node replacements from highest start position backward, and calls `make_attr_token_stream`. That function uses a delimiter stack to convert flat open/close delimiter tokens into nested `AttrTokenTree::Delimited` values. Plain stream reconstruction flattens `AttrsTarget`s by placing outer attributes before target tokens and reinserting inner attributes inside brace or invisible-delimited bodies. `TokenStream::push_tree` and `push_stream` use `Token::glue` when the previous spacing allows. `TokenCursor::inlined_next` descends into delimited streams, emits explicit delimiters unless skipped, and returns EOF when the outer stream is exhausted.

## Dependencies
The module relies on `crate::token` for tokens, delimiters, and gluing; AST traits `HasAttrs`/`HasTokens`; `Attribute`/`AttrVec`; `rustc_span` spans and symbols; `rustc_data_structures` stable hashing/sync markers; `thin_vec` for compact replacement lists; and serialization derives from `rustc_serialize`/`rustc_macros`.

## Integration Points
Parser token collection stores lazy streams here for AST nodes. Expansion and cfg stripping inspect `AttrTokenStream`/`AttrsTarget` to retain or remove attributed targets before proc-macro invocation. Pretty-printing and proc-macro bridges depend on `Spacing` behavior. Doc comments are transformed into `#[doc = r"..."]` token trees before attribute-style consumers need them.

## Risks
Range replacement math is easy to corrupt because `ParserRange` and `NodeRange` operate in different coordinate systems. Nested cfg replacements rely on reverse processing to let outer replacements overwrite inner ones. Delimiter handling intentionally ignores malformed unmatched closing delimiters, so parser recovery can affect resulting token streams. `LazyAttrTokenStream` deliberately panics on encode/decode/hash; callers must materialize or avoid those operations. Spacing regressions can change proc-macro observable output and pretty-printing.

## Test/Build Signals
No direct tests live in this file. Parser, macro expansion, proc-macro, cfg_attr, rustfmt/pretty-printing, and doc-comment tests are the practical coverage. The 64-bit `size_asserts` guard memory layout for token stream types that appear in many AST nodes.
