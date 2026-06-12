# Research: sources/llvm-project/mlir/utils/vscode/cpp-grammar.json

## Purpose
This TextMate grammar injects MLIR syntax highlighting into C++ raw strings delimited as MLIR strings. It lets snippets such as `R"mlir(... )mlir"` be tokenized as embedded MLIR inside C++ files.

## Important APIs/Data Structures
The grammar has scope name `source.cpp.mlir` and an `injectionSelector` of `L:source.cpp -string.quoted.double.cpp -string.quoted.double.raw`. Its repository defines `mlir-raw-string`, with `begin` matching `R"(?i:mlir)(\()` and `end` matching `\)(?i:mlir)"`. The embedded content block sets `contentName` to `source.mlir` and includes the `source.mlir` grammar.

## Control Flow
VS Code's TextMate engine applies this grammar as an injection into C++ scopes. When the raw-string begin pattern is found, it emits C++ string delimiter tokens, treats the body as MLIR until the matching `)mlir"` terminator lookahead, and delegates tokenization of the body to the MLIR grammar.

## Dependencies
The file depends on VS Code/TextMate injection support, the base C++ grammar exposing `source.cpp`, and the MLIR grammar registered as `source.mlir`. It is referenced from `package.json` under contributed grammars.

## Integration Points
The direct integration point is the `package.json` grammar contribution with `injectTo: ["source.cpp"]` and `embeddedLanguages: {"source.mlir": "mlir"}`. It improves highlighting in C++ tests or code that embed MLIR assembly as raw strings.

## Risks
The injection deliberately excludes existing double-quoted and raw-string scopes, so behavior depends on TextMate scope ordering. The delimiter only supports the `mlir` raw-string tag case-insensitively; other MLIR-containing delimiters will not highlight. Regex escaping or lookahead mistakes can cause highlighting to consume too much or too little of a C++ file.

## Test/Build Signals
The practical test signal is opening a C++ file containing an `R"mlir(...)mlir"` string and seeing MLIR scopes inside the string. Packaging validation comes from the extension loading this grammar contribution without JSON or grammar errors.
