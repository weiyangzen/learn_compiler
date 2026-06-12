# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/expand_macro.rs

## Purpose
This module implements recursive macro expansion at the caret, returning the macro name and formatted expansion for editor display.

## Important APIs/Data Structures
- `ExpandedMacro` stores the macro `name` and formatted `expansion`.
- `expand_macro(db, position)` is the main entry point.
- `expand_macro_recur` expands macro calls and attr macros recursively while accumulating errors and span maps.
- `expand` replaces nested macro invocations inside expanded syntax.
- `format`/`_format` prettify expansions, using test-only trimming or native rustfmt invocation.

## Control Flow
The entry point parses the file, picks an identifier token, handles derive macro pseudo-expansions specially, then descends into macros to find attr macros or `ast::MacroCall`s. It recursively expands allowed builtin, declarative, attr, derive, include, and nested macro cases, merges span maps for pretty printing, prefixes expansion errors, and formats the result.

## Dependencies
The module depends on HIR expansion APIs (`ExpandDatabase`, `ExpandResult`, `Semantics`), `ide_db` token helpers and macro prettification, `span::SpanMap`, `SyntaxEditor`, syntax AST types, `stdx::format_to`, and native `toolchain::Tool::Rustfmt` outside test/wasm/emscripten builds.

## Integration Points
It backs the editor command "Expand macro recursively at caret" and is exposed through `Analysis`. It also relies on crate/edition data to run rustfmt correctly for native formatting.

## Risks
Macro hygiene, derive pseudo-expansions, eager builtins, include files, `$crate` formatting, and nested attr/proc macro expansion all have specialized behavior. Formatting falls back if rustfmt fails, and native-only rustfmt use must remain target-gated.

## Test/Build Signals
The local tests cover allowed and disallowed builtins, recursive macro_rules expansion, match-like macros, nested macro definitions, expansion errors, `$crate`, derive macros, eager expansion, include/include_str-adjacent behavior, signatures/generics/fields, and regressions. Focused signal: `cargo test -p ide expand_macro`.
