# Research: sources/llvm-project/mlir/utils/vscode/package.json

## Purpose
This manifest defines the MLIR VS Code extension. It declares metadata, activation events, scripts, dependencies, language contributions, TextMate grammars, custom editors, user settings, commands, and context menus.

## Important APIs/Data Structures
The package is named `vscode-mlir`, displayed as `MLIR`, version `0.0.16`, published under `llvm-vs-code-extensions`, and targets VS Code `^1.75.0`. The extension entry point is `./out/extension`. Scripts cover TypeScript prepublish, compile/watch, clang-format, VSIX packaging, VS Marketplace publishing, OpenVSX publishing, and git-clang-format.

Contributed languages include `mlir`, `mlir-injection`, `pdll`, and `tablegen`. Grammar contributions register `source.mlir`, Markdown injections, C++ raw-string injections, `source.pdll`, and `source.tablegen`. Configuration keys expose enable flags, server paths, compilation database lists, additional server args, and `mlir.onSettingsChanged`. Commands include `mlir.restart` and `mlir.viewPDLLOutput`.

## Control Flow
VS Code reads this manifest on extension discovery. Activation occurs for MLIR bytecode file systems/custom editors and when MLIR, PDLL, or TableGen documents open. The extension loads `./out/extension`, registers grammars and language configurations, exposes settings, and contributes commands and a PDLL-only editor context menu entry for viewing PDLL output.

## Dependencies
Runtime dependencies include `base64-js`, `chokidar`, `minimatch`, `semver`, and `vscode-languageclient`. Development dependencies include VS Code and Node typings, `@vscode/vsce`, `clang-format`, `ovsx`, TypeScript, and `vscode-test`. The manifest also depends on local files such as `grammar.json`, `markdown-grammar.json`, `cpp-grammar.json`, `pdll-grammar.json`, `tablegen-grammar.json`, the language configuration JSON files, and the compiled `out/extension`.

## Integration Points
This is the central integration point for the VS Code extension. It connects source code, package scripts, grammar files, language configuration files, custom editor support for `*.mlirbc`, language servers for MLIR/PDLL/TableGen, and marketplace packaging. It also ties `mlir.viewPDLLOutput` to the editor context menu only when `editorLangId == pdll`.

## Risks
Manifest drift is a major risk: contributed grammar paths, language configuration paths, scripts, and the compiled `main` entry must stay aligned with files and build output. The `compile` script uses `tsc -watch`, which may be unintuitive for automation. Server path settings are user-provided strings, so extension runtime code must handle missing or invalid executables. Activation event or language id changes can make features appear unavailable even when code exists.

## Test/Build Signals
Useful signals include `npm ci`, `npm run compile`, launching the extension host, opening `.mlir`, `.pdll`, and `.td` files, verifying custom editor selection for `*.mlirbc`, checking Markdown/C++ grammar injections, and invoking `mlir.restart` or `mlir.viewPDLLOutput`. Packaging with `vsce package` validates much of the manifest surface.
