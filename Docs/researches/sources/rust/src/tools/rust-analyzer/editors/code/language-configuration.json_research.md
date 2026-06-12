# Research: sources/rust/src/tools/rust-analyzer/editors/code/language-configuration.json

## Purpose
This JSON file configures VS Code language behavior for Rust in the rust-analyzer extension: comments, bracket matching/colorization, auto-closing pairs, surrounding pairs, indentation rules, and folding markers.

## Important APIs/Data Structures
Top-level keys are `comments`, `brackets`, `colorizedBracketPairs`, `autoClosingPairs`, `autoCloseBefore`, `surroundingPairs`, `indentationRules`, and `folding`. Comment delimiters are `//` and `/* */`. Bracket pairs include braces, brackets, and parentheses. Folding markers match `// region:` and `// endregion`.

## Control Flow
VS Code reads this declarative configuration when the Rust language mode is active. It applies regex-based indentation increases for unmatched `{` or `(` not followed by quote-like characters, indentation decreases before `}` or `)`, auto-closes configured pairs outside strings, and recognizes configured region folding comments.

## Dependencies
The file depends on VS Code's language configuration schema and regex engine. It has no Rust crate dependencies.

## Integration Points
The rust-analyzer VS Code extension packages or references this configuration to shape editor ergonomics. It complements syntax highlighting and language-server features but is handled by the editor client rather than the LSP server.

## Risks
Regex indentation rules can mis-handle Rust syntax inside raw strings, comments, macros, attributes, or unusual quote/bracket combinations. Auto-closing backticks and triple backticks may be useful in Markdown doc comments but could surprise users in Rust strings or comments. Folding markers are tied to the exact `// region:` spelling.

## Test/Build Signals
Signals are mostly extension-level: opening Rust files in VS Code should show correct bracket pairing, auto-closing, indentation, and region folding. JSON validity is the basic build signal; manual or extension integration tests provide behavioral confidence.
