# Research: sources/rust/compiler/rustc_ast_pretty/src/pprust/state.rs

## Purpose
This file is the central AST pretty-printing state for `rustc_ast_pretty::pprust`. It owns crate-level printing entry points, comment recovery from source text, token/tree printing, shared formatting helpers, and the `PrintState` trait used by AST and HIR pretty-printers.

## Important APIs and Data Structures
`print_crate` prints an AST crate while preserving comments gathered from the original file. `print_crate_as_interface` prints a crate in sdylib-interface mode without comment state. `State` wraps `pp::Printer`, optional `Comments`, annotation hooks, and an interface-mode flag. `PpAnn` and `AnnNode` provide pre/post annotation callbacks for identifiers, blocks, items, expressions, patterns, and crates. `Comments` stores lexer-derived non-doc comments in reverse order for efficient popping. `PrintState` exposes common helpers for comments, attributes, generic args, conversion-to-string helpers, token streams, types, statements, blocks, macros, and paths.

## Control Flow
`print_crate` constructs `State` with gathered comments, then calls `print_crate_inner`. `print_crate_inner` emits a shebang first, optionally synthesizes expanded-crate prelude attributes, prints inner crate attributes, delegates every item to `print_item`, drains remaining comments, and posts a crate annotation. Comment control flows through `maybe_print_comment`, `maybe_print_trailing_comment`, and `print_remaining_comments`, each consuming from `Comments`. Token stream control flows through `print_tt`, `print_tts`, and `print_mac_common`, using spacing metadata and fallback spacing rules to avoid token merging or legacy proc-macro output breakage.

## Dependencies
The file depends heavily on `rustc_ast` tokens, token streams, attributes, AST node types, and utility classifiers; `rustc_span` source positions and identifier printing; `rustc_lexer` for comment gathering; and the local `pp` printer abstraction. It also depends on sibling modules `expr`, `fixup`, and `item` through shared `State` methods and `FixupContext`.

## Integration Points
Item printing is implemented in `state/item.rs`, expression printing in `state/expr.rs`, and parenthesization/statement-boundary policy in `state/fixup.rs`. Macro, attribute, token, type, block, statement, pattern, and path helpers here are called throughout those sibling files. External users enter through crate-printing functions and the `to_string` family of helper methods.

## Risks
Whitespace logic in `space_between` is compatibility-sensitive because proc macros and `stringify!` consumers can depend on exact token stream display. Comment positioning depends on span ordering and lexer classification, so malformed or synthetic spans can move comments unexpectedly. Attribute printing assumes parsed attributes are not printed and unwraps unparsed args. Interface mode suppresses dummy-span prelude items, so span semantics matter.

## Test/Build Signals
The sibling `tests.rs` exercises `to_string`, function printing, and variant printing. Build coverage should include `rustc_ast_pretty` tests plus parser round-trip tests because this file aims to produce parseable, meaning-preserving source. The listed source compiles only if its sibling modules and imported rustc crates agree on AST and token APIs.
