# Research: sources/rust/compiler/rustc_parse/src/parser/item.rs

## Purpose

`item.rs` implements Rust item parsing for `rustc_parse::parser::Parser`. It is the parser layer that turns module-level, associated, and foreign-item token streams into AST item nodes. Its entry points include crate/module parsing (`parse_crate_mod`, `parse_mod`), ordinary item parsing (`parse_item`, `parse_item_common`, `parse_item_kind`), associated item parsing (`parse_impl_item`, `parse_trait_item`, `parse_assoc_item`), foreign item parsing (`parse_foreign_item`), and function signature/body parsing (`parse_fn`, `parse_fn_decl`, `parse_fn_params`).

The file also owns many item-specific recoveries: misplaced or missing item keywords, wrong separators in fields and item lists, malformed macro items, `let` at module scope, semicolon-vs-block mistakes, trait alias restrictions, `impl` front matter ambiguity, and function qualifier ordering.

## Important APIs and Data Structures

- `Parser::parse_crate_mod()` parses a full crate by delegating to `parse_mod(exp!(Eof))` and constructing `ast::Crate`.
- `Parser::parse_mod(term)` parses inner attributes, then a sequence of items until `term` (`Eof` for files, `CloseBrace` for inline modules), returning `(AttrVec, ThinVec<Box<Item>>, ModSpans)`.
- `Parser::parse_item(force_collect, allow_const_block_items)` parses an optional top-level `Item`, collecting tokens when required for macro/proc-macro compatibility.
- `Parser::parse_item_common(...)` handles outer attributes, visibility, default/final modifiers, token collection, and AST `Item` construction.
- `Parser::parse_item_kind(...)` is the central discriminator for item syntax. It recognizes `use`, function items, `extern crate`, foreign modules, `static`, `trait`, `impl`, inline const block items, `const`, `reuse` delegation, `mod`, `type`, `enum`, `struct`, `union`, builtin items, `macro`, `macro_rules!`, recovered import-like keywords, and macro invocation items.
- `ReuseKind` distinguishes path-like delegation from impl delegation for the experimental `reuse` syntax.
- `FnParseMode` controls function parsing by context. It supplies `req_name`, `FnContext`, and `req_body`, allowing the same parser to parse free functions, trait methods, impl methods, and foreign functions.
- `FnContext` identifies free, trait, and impl function contexts for diagnostics.
- `IsDotDotDot` allows `req_name` to treat C-variadic `...` specially in extern declarations.
- `FrontMatterParsingMode` distinguishes real function declarations from function pointer types, so `const` and `async` can be rejected for function pointer front matter.
- `IsMacroRulesItem` represents whether a `macro_rules` item start was detected and whether the `!` was present.

## Control Flow

Module parsing starts in `parse_crate_mod` or `parse_item_mod`. Both use `parse_mod`, which reads inner attributes, repeatedly consumes incorrect semicolons, and calls `parse_item`. If parsing stops before the terminator, `parse_mod` emits item-context diagnostics such as rejecting global `let`.

Item parsing flows through `parse_item` into `parse_item_`, which recovers conflict markers, parses outer attributes, and calls `parse_item_common`. `parse_item_common` first handles metavariable item expansions via `eat_metavar_seq(MetaVarKind::Item, ...)`. Otherwise it wraps parsing in `collect_tokens`, parses visibility and defaultness, calls `parse_item_kind`, then builds an `Item` with dummy node id and captured tokens supplied later by token collection.

`parse_item_kind` is a prioritized chain of grammar tests. Ordering is important: `use` must avoid closure syntax, function front matter must be recognized before `extern` and other qualifiers are consumed incorrectly, unsafe extern blocks are checked separately, const block items are checked before const items, and macro invocations are a fallback after keyword item forms fail. If sensitive keyword matching fails, it retries with case-insensitive keyword recovery before accepting macro invocation syntax.

Aggregate item parsing has specialized flows. `parse_item_trait` parses optional impl restriction, constness, safety, `auto`, trait name, generics, bounds, and then either a trait alias (`=` bounds `;`) or a trait item list. `parse_item_impl` parses constness, safety, generics, polarity, the first type, optional `for` and second type, where clause, and impl item list, then classifies trait impl versus inherent impl. `parse_item_enum`, `parse_item_struct`, and `parse_item_union` parse ADT names, generics, where clauses, and field/variant bodies while recovering common spelling and delimiter mistakes.

Item lists inside traits, impls, and extern blocks use `parse_item_list`. It expects `{`, parses inner attributes into the enclosing attr list, then repeatedly invokes a supplied item parser. It returns `ThinVec<T>` and has recovery for semicolon-delimited empty blocks, doc comments before `}`, non-items in item lists, and parse errors that require consuming the remaining block.

Function parsing starts when `parse_item_kind` recognizes front matter. `parse_fn` parses qualifiers through `parse_fn_front_matter`, then name, generics, parameter/return declaration, optional contract, where clause, and body. `parse_fn_body` accepts either `;` or a block depending on `FnParseMode::req_body`, recovers `fn foo() = expr;`, and uses `in_fn_body` plus `fn_body_missing_semi_guar` to preserve useful AST shape after missing-semicolon recovery.

Parameter parsing uses `parse_fn_params`, `parse_param_general`, and `parse_self_param`. It allows self only in the first position, uses `FnParseMode::req_name` to decide whether unnamed parameters are permitted, handles C-variadic `...`, recovers failed parameters with dummy args, and deduplicates recovered parameter names.

## Dependencies

This file depends heavily on `rustc_ast` item, type, pattern, token, and tokenstream structures such as `Item`, `ItemKind`, `AssocItem`, `ForeignItem`, `Fn`, `FnSig`, `Generics`, `Ty`, `VariantData`, `FieldDef`, `UseTree`, `Visibility`, `TokenKind`, `Delimiter`, and `TokenTree`.

It uses parser sibling modules through `super`: diagnostics helpers (`ConsumeClosingDelim`, `dummy_arg`), type parsing knobs (`AllowPlus`, `RecoverQPath`, `RecoverReturnSign`), and shared parser APIs/types from `mod.rs` (`Parser`, `ForceCollect`, `AllowConstBlockItems`, `FollowedByType`, `PathStyle`, `Trailing`, `UsePreAttrPos`, `AttrWrapper`, token expectation types, and `Recovered`).

Diagnostics come from `crate::errors`, `rustc_errors`, and lint buffering for `VARARGS_WITHOUT_PATTERN`. Feature gates are recorded through `self.psess.gated_spans`, including gates for specialization, const trait impls, const block items, generic const items, trait aliases, auto traits, decl macros, unsafe fields, default field values, pin ergonomics, final associated functions, and function delegation.

## Integration Points

`item.rs` is the source of crate/module AST item construction for the parser. Other parser modules call its public or pub-super methods when they need item-like grammar in statement, macro, trait, impl, or extern contexts. `nonterminal.rs` depends on `parse_item`, `parse_foreign_item`, `parse_impl_item`, and `parse_trait_item` indirectly when macro nonterminals capture item or statement fragments.

The token collection integration is central. `parse_item_common`, enum variants, fields, tuple fields, parameters, and nonterminal captures use `collect_tokens` or `collect_tokens_no_attrs` so AST nodes can later expose token streams for attributes, proc macros, pretty-printing, rustfmt, and macro expansion.

The AST conversion layer is also important. `parse_assoc_item` parses with item grammar and then converts `ItemKind` to `AssocItemKind`, with special recovery for associated `static`. `parse_foreign_item` similarly converts `ItemKind` to `ForeignItemKind`, recovering `const` as immutable static-like foreign items when possible.

## Risks

`parse_item_kind` is order-sensitive. Moving branches can change how ambiguous syntax is interpreted, especially around `use` closures, `async`/`const` function qualifiers, unsafe extern blocks, inline const blocks, type const syntax, `reuse`, `union`, and macro invocations.

Recovery code often uses snapshots and speculative parsing. Bugs can consume too many tokens, emit duplicate diagnostics, or create AST nodes whose spans/tokens mislead later passes. This is especially risky in enum/struct field recovery, const missing-semicolon recovery, malformed function front matter, and macro item parsing.

Token collection must remain synchronized with parser movement. Changes to `collect_tokens` call sites, trailing-token decisions, or delimiter recovery can affect proc macro inputs and incremental token preservation even when AST shape appears unchanged.

Feature gates are recorded during parsing. Forgetting to gate a new syntax branch, or gating too broad a span, changes stability behavior and diagnostics.

Function parameter parsing has edition-sensitive behavior. Trait parameter names, `async` in 2015 spans, variadic parameters, and spans originating from macros all need careful treatment.

## Test and Build Signals

Useful signals include parser UI tests that exercise item grammar and diagnostics: modules, item lists, traits, impls, extern blocks, functions, ADTs, macro items, visibility, and misplaced qualifiers. Because this file emits many structured diagnostics, compiletest stderr snapshots are likely the strongest regression signal.

Build signals should include `rustc_parse` unit tests, parser UI suites, and rustfmt-facing parser behavior where public APIs such as `parse_visibility`, `parse_fn_decl`, and item parsing are consumed externally. Macro-related changes should also be tested through macro_rules/proc-macro scenarios to confirm captured token streams and nonterminal item captures remain stable.
