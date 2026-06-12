# Research: sources/llvm-project/mlir/utils/vscode/pdll-grammar.json

## Purpose
This TextMate grammar provides syntax highlighting for PDLL files in the MLIR VS Code extension. It identifies PDLL comments, strings, numeric constants, includes, user constraints, rewrites, patterns, metadata, variables, and expression forms.

## Important APIs/Data Structures
The grammar has `name: PDLL`, file type `pdll`, and scope name `source.pdll`. Repository rules include `comment`, `string`, `string_block`, `integer`, `include`, `argument_or_result_list`, `user_constraint`, `user_rewrite`, `pattern_metadata`, `pattern`, `inside_pattern`, `variable_constraint`, `variable_definition`, `expressions`, `attr_expr`, `call_expr`, `identifier_expr`, `op_expr`, and `type_expr`.

Important token scopes include `keyword.other.pdll`, `keyword.control.pdll`, `entity.name.type.pdll`, `entity.name.function.pdll`, `entity.name.variable.pdll`, `variable.other.enummember.pdll`, `constant.numeric.pdll`, `string.quoted.double.pdll`, `string.quoted.triple.pdll`, and `comment.line.double-slash.pdll`. Inline C++ blocks inside `[{ ... }]` include `source.cpp`.

## Control Flow
TextMate applies top-level patterns in order: comments, strings, string blocks, integers, includes, user constraints, user rewrites, patterns, and then inside-pattern expressions. Begin/end rules create nested regions for `Constraint`, `Rewrite`, `Pattern`, blocks, arrows, argument lists, parentheses, and angle-bracketed expressions. Recursion occurs through `#expressions` and `#inside_pattern`, allowing nested calls and grouped constructs.

## Dependencies
The grammar depends on VS Code's TextMate engine and is contributed by `package.json` for the `pdll` language. It optionally embeds the `source.cpp` grammar inside native code blocks. The language configuration for brackets and comments comes from `pdll-language-configuration.json`.

## Integration Points
This file integrates with `.pdll` documents, Markdown fenced-code highlighting through `markdown-grammar.json`, and the extension's PDLL language-server settings and commands. Its scope names determine how themes color PDLL constructs.

## Risks
Regex-based parsing may mis-highlight nested angle brackets, complex generics, escaped delimiters, or malformed PDLL. Some identifier regexes allow empty or broad matches such as `[a-zA-Z_0-9]*`, which can produce surprising captures. Embedded C++ highlighting depends on `source.cpp` being available. Because grammar rules are ordered, broad expression rules can mask more specific constructs if changed carelessly.

## Test/Build Signals
Practical validation requires opening `.pdll` files and checking highlighting for `Pattern`, `Constraint`, `Rewrite`, `attr<...>`, `type<...>`, `op<...>`, variable definitions, comments, strings, and C++ blocks. Packaging or extension host startup should catch malformed JSON; visual scope inspection catches grammar regressions.
