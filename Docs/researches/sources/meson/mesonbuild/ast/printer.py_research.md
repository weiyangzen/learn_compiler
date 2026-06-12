# Research: sources/meson/mesonbuild/ast/printer.py

## Purpose

This file implements printer visitors for Meson ASTs. `AstPrinter` formats AST nodes back into normalized Meson source, `RawPrinter` reconstructs source while preserving explicit syntax and whitespace nodes visited by `FullAstVisitor`, and `AstJSONPrinter` serializes AST structure and source locations into dictionaries.

## Important APIs/Data Structures

- `precedence_level()` maps parser node classes to binding-power levels used to decide when arithmetic subexpressions require parentheses.
- `AstPrinter` stores emitted text in `result`, controls indentation with `indent` and `node.level`, and optionally updates node line numbers while printing.
- `RawPrinter` extends `FullAstVisitor` and appends literal token values, preserving symbols and whitespace through full traversal.
- `AstJSONPrinter` stores nested dict/list data in `result` and records node type plus `lineno`, `colno`, `end_lineno`, and `end_colno`.

## Control Flow

`AstPrinter` methods append formatted text for each node type. It prints primitives, arrays, dicts, calls, methods, assignments, loops, conditionals, ternaries, indexes, and argument lists. `visit_ArgumentNode()` switches to multi-line formatting when argument count exceeds `arg_newline_cutoff` or non-elementary arguments are present. `visit_ArithmeticNode()` compares precedence of outer and inner expressions and adds parentheses where formatting without them would change meaning. `post_process()` removes trailing whitespace before newlines.

`RawPrinter` uses `FullAstVisitor` hooks, adding node values for default nodes and explicit representations for booleans, numbers, strings, `continue`, and `break`. It relies on `FullAstVisitor.exit_node()` to visit whitespace attached to nodes.

`AstJSONPrinter` changes `self.current` while descending into children. Helper methods `_accept()`, `_accept_list()`, and `_raw_accept()` isolate nested dict construction. Each node-specific visitor records structural children, operator/name/value metadata, and then calls `setbase()`.

## Dependencies

The file depends on `mesonbuild.mparser` for node classes, `AstVisitor` and `FullAstVisitor` from `ast/visitor.py`, `MesonBugException`, regular expressions, and typing. `AstPrinter` expects `node.level` to have been populated by `AstIndentationGenerator` from `postprocess.py`.

## Integration Points

The printers are used by Meson rewrite, formatting, and AST introspection flows. `AstPrinter` produces normalized Meson language text after AST transformations. `RawPrinter` is suited to lossier/lossless token-preserving output paths. `AstJSONPrinter` supports tools that consume AST shape and source coordinates.

## Risks

- `precedence_level()` must be kept aligned with parser precedence; missing node types raise `MesonBugException`.
- `AstPrinter` ignores `ParenthesizedNode` in precedence handling except by looking through it, so explicit user parentheses may not round-trip in normalized output.
- String escaping is minimal and specialized for Meson single-quoted strings.
- Multi-line argument formatting is heuristic and can change formatting substantially.
- JSON serialization is structural, not a full source-preserving representation.

## Test/Build Signals

Important tests include AST rewrite golden-output tests, precedence/parentheses round trips, multiline function calls, conditionals, foreach blocks, raw printing with comments/whitespace, and JSON AST snapshots. Build failures would likely show as changed formatted output, syntax changes after printing, or missing fields in JSON AST output.
