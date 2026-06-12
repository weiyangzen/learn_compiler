# Research: sources/llvm-project/mlir/utils/vscode/markdown-grammar.json

## Purpose
This TextMate injection grammar highlights MLIR-family fenced code blocks inside Markdown. It supports `mlir`, `pdll`, and `tablegen` fences and maps each block to the corresponding embedded language grammar.

## Important APIs/Data Structures
The grammar uses scope name `markdown.mlir.codeblock` and injection selector `L:text.html.markdown`. Its repository defines `mlir-code-block`, `pdll-code-block`, and `tablegen-code-block`. Each block begins on triple-or-more backtick or tilde fences with a case-insensitive language tag, captures Markdown punctuation and language attributes, and sets embedded content names to `meta.embedded.block.mlir`, `meta.embedded.block.pdll`, or `meta.embedded.block.tablegen`.

## Control Flow
The TextMate engine injects this grammar into Markdown. It detects a supported fenced-code opener, continues tokenizing lines while they are not the matching closing fence, and delegates body tokenization to `source.mlir`, `source.pdll`, or `source.tablegen`.

## Dependencies
The grammar depends on the Markdown grammar exposing `text.html.markdown`, and on language grammars registered under `source.mlir`, `source.pdll`, and `source.tablegen`. It is contributed by `package.json` with embedded-language mappings.

## Integration Points
The file integrates with README and documentation authoring for MLIR, PDLL, and TableGen snippets. `package.json` contributes it as an injection grammar for Markdown and maps embedded scopes back to VS Code language ids so editor features can understand the block language.

## Risks
Fence matching is regex-based and can be sensitive to indentation, attributes, and mixed backtick/tilde usage. Only explicit `mlir`, `pdll`, and `tablegen` language tags are recognized. If embedded scope names drift from the `package.json` `embeddedLanguages` map, highlighting may remain but language association can break.

## Test/Build Signals
The main test signal is visual tokenization of Markdown fenced code blocks for all three language tags. JSON validity and grammar contribution loading are checked when VS Code loads or packages the extension.
