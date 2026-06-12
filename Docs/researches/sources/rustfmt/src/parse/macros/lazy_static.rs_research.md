# Research: sources/rustfmt/src/parse/macros/lazy_static.rs

## Purpose
This file parses `lazy_static!` macro content into structured static declarations so rustfmt can format the contained visibility, identifier, type, and initializer expression.

## Important APIs/Data Structures
`parse_lazy_static` returns `Option<Vec<(ast::Visibility, symbol::Ident, Box<ast::Ty>, Box<ast::Expr>)>>`. The local `parse_or!` macro wraps parser calls with diagnostic cancellation/reset and early `None` on failure.

## Control Flow
The parser loops until EOF. Each iteration parses visibility, consumes `static ref`, parses identifier, colon, type, equals sign, expression, and semicolon, then pushes the tuple into the result vector.

## Dependencies
It depends on rustc AST/token/tokenstream/parser symbols, and uses the parser builder from `parse/macros/mod.rs` through `RewriteContext`.

## Integration Points
Macro rewriting code can call this to avoid treating `lazy_static!` contents as raw text. It provides AST nodes that can be passed into existing type and expression rewriting machinery.

## Risks
Several `eat_*` calls are noted as needing conversion to strict parsing; currently malformed syntax around required keywords/punctuation may be silently consumed or mishandled. Any parser diagnostic causes reset and `None`, so callers must have fallback behavior.

## Test/Build Signals
No unit tests are local. Fixtures should include public/private lazy statics, multiple entries, malformed missing punctuation, and expressions/types that trigger rustc parser diagnostics.
