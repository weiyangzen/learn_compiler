# Research: sources/rust/src/tools/rust-analyzer/editors/code/package.json

## Purpose
This manifest defines the rust-analyzer Visual Studio Code extension package. It combines npm package metadata, build/test scripts, runtime and development dependencies, activation events, the extension entry point, and the complete VS Code contribution surface for commands, settings, views, grammars, problem matchers, semantic tokens, walkthroughs, and language registration.

## Important APIs/Data Structures
- Top-level package metadata sets `name`, `displayName`, `publisher`, `version`, `main`, `type`, license, repository, icon, keywords, categories, and VS Code engine compatibility.
- `scripts` defines the extension lifecycle: esbuild bundling, source-map builds, watch mode, packaging with `vsce`, formatting, linting, typechecking, and VS Code test launch.
- `dependencies` includes VS Code LSP client support plus visualization helpers such as D3/Graphviz and HPCC WASM for graph views.
- `devDependencies` fixes the TypeScript, ESLint, Prettier, VS Code type/test, esbuild, and package publishing toolchain used by the editor extension.
- `activationEvents` starts the extension for Rust workspaces discovered through `Cargo.toml`, `rust-project.json`, or `.rust-project.json`.
- `contributes` is the main schema object: it declares a Cargo task definition, 45 commands, two keybindings, hundreds of configuration properties, Rust and `.rast` languages, one syntax-tree grammar, JSON validation, menus, views, semantic token scopes/types/modifiers, problem matchers/patterns, and walkthrough content.

## Control Flow
VS Code reads this file before extension code runs. It uses activation events to decide when to load `./out/main`, then wires commands, keybindings, menus, views, language metadata, grammar registration, settings UI, task/problem parsing, and semantic token styling into the editor. npm scripts drive build flow: `pretest` runs `typecheck` and `build`, `test` launches the compiled test runner, and `vscode:prepublish` emits the minified bundle used for packaging.

## Dependencies
The manifest depends on VS Code's extension host contract, `vscode-languageclient` for LSP integration, Node 20-targeted esbuild output, TypeScript/ESLint/Prettier config files in the same extension directory, and extension implementation files under `src`. It also references local assets and metadata files such as `icon.png`, `language-configuration.json`, `ra_syntax_tree.tmGrammar.json`, walkthrough markdown, and test runner output.

## Integration Points
This file is the bridge between rust-analyzer server capabilities and VS Code UI. Settings are consumed by the TypeScript extension and forwarded to the server; commands map to command implementations in the extension; task definitions and problem matchers integrate Cargo/rustc output with VS Code tasks; language and grammar declarations register Rust files and rust-analyzer syntax-tree dumps; views expose dependencies and syntax-tree explorers when matching context keys are set.

## Risks
- The manifest is large and schema-sensitive; malformed JSON or mismatched contribution IDs can break extension activation or hide commands/settings.
- Command IDs, view IDs, context keys, and configuration keys must stay synchronized with TypeScript implementation code.
- Activation is disabled for untrusted workspaces because configured binaries and Rust toolchain binaries can execute arbitrary code; changes to trust behavior are security-sensitive.
- Dependency and engine changes must remain compatible with the bundled extension host and Node target.

## Test/Build Signals
Useful local signals are `npm run typecheck`, `npm run lint`, `npm run build`, `npm run test`, and `npm run package` from `editors/code`. VS Code marketplace/package validation should also parse all `contributes` entries, including settings schemas, problem patterns, semantic-token declarations, and walkthrough metadata.
