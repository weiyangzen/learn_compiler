# Research: sources/meson/mesonbuild/mparser.py

## Purpose

This file implements the lexer, AST node model, and recursive descent parser for Meson's definition language. It turns `meson.build` and machine-file text into a whitespace-preserving AST used by the interpreter and AST tooling.

## Important APIs/Data Structures

- `Lexer`: tokenizes Meson source into `Token` objects, handling keywords, strings, numbers, comments, whitespace, line continuations, and bracket-sensitive newlines.
- `Parser`: recursive descent parser with precedence levels `e1` through `e10`, plus block parsers for `if`, `foreach`, and test-only `testcase`.
- `ParseException` and `BlockParseException`: formatted syntax errors with source-line/caret context; parse exceptions may carry a partial AST.
- AST nodes: `BaseNode`, `CodeBlockNode`, `ArgumentNode`, `ArrayNode`, `DictNode`, `FunctionNode`, `MethodNode`, `AssignmentNode`, `IfClauseNode`, `ForeachClauseNode`, `TernaryNode`, and expression/operator nodes.
- Operator maps: `COMPARISON_MAP`, `ADDSUB_MAP`, `MULDIV_MAP`, and `ALL_STRINGS`.

## Control Flow

`Lexer.lex()` scans the input from left to right, matching regex token specifications before single-character tokens. It tracks line/column positions and nesting depth so newlines inside parentheses, brackets, or braces become whitespace. It rejects UTF-8 BOM input and double-quoted strings, decodes string delimiters, updates line positions for multiline strings, emits warnings for future reserved keywords and newline-containing single strings, and yields `Token` objects.

`Parser.__init__()` creates the lexer stream and primes `current`. `getsym()` advances tokens while collecting whitespace/comment/eol tokens for later attachment. `create_node()` attaches accumulated whitespace to the next AST node. `parse()` parses a top-level `CodeBlockNode` and then requires EOF.

Expression parsing is layered by precedence: assignment and ternary in `e1`, `or`, `and`, comparisons including `not in`, additive, multiplicative, unary, function/method/index calls, parentheses/arrays/dicts, and elementary values. `args()` parses positional and keyword arguments, while `key_values()` parses dict entries. `codeblock()` repeatedly parses lines until the current token no longer follows an end-of-line sequence. Block parsers validate matching terminators with `block_expect()` to report the starting block location on mismatch.

## Dependencies

The parser depends only on Python standard modules plus Meson's `MesonException` and logging helpers. Type-checking references `AstVisitor`, allowing nodes to dispatch to visitor methods via `BaseNode.accept()`.

## Integration Points

The interpreter consumes the AST produced here to evaluate Meson files. Formatting and rewriting tools benefit from retained whitespace nodes and token byte spans. Error reporting integrates with Meson logging through `mlog.code_line()`. Machine-file parsing uses the `machinefile=True` lexer option to allow `~` identifiers.

## Risks

Whitespace preservation makes token advancement order sensitive; parser changes can affect formatting tools as well as evaluation. Nested ternaries are explicitly rejected, and grammar additions need careful precedence placement. `ArgumentNode` currently warns for duplicate kwargs but marks this as a future error. Lexer regex order is significant, especially for multiline strings and fstrings. Unit-test-only `testcase` syntax is gated by an environment variable, so behavior differs under Meson's project tests.

## Test/Build Signals

Signals include parser unit tests for all expression precedence levels, block terminator errors, whitespace retention, multiline strings and fstrings, machine-file identifiers, invalid tokens, duplicate kwargs warnings, `not in` parsing, rejected nested ternaries, and partial AST attachment on parse failure. Build-level signals are successful configuration of representative Meson projects and stable AST output for formatting/introspection tools.
