# Research: sources/rust/compiler/rustc_passes/src/debugger_visualizer.rs

## Purpose
This file collects `#[debugger_visualizer]` attributes from the AST and turns each referenced file into a `DebuggerVisualizerFile` query result for later codegen/debug-info use.

## Important APIs/data structures
`DebuggerVisualizerCollector` stores the `Session` and accumulated `Vec<DebuggerVisualizerFile>`. `check_for_debugger_visualizer` parses only the `debugger_visualizer` attribute, resolves the configured path, reads the binary file contents, and records the visualizer type. The `debugger_visualizers` query returns all files for the local crate.

## Control flow
The query borrows the resolver-owned AST crate from `tcx.resolver_for_lowering()`, creates a collector, and visits the crate. The visitor checks crate-level attributes and module item attributes, because visualizers are meaningful at those positions. For each parsed visualizer, it calls `resolve_path`; path resolution errors are emitted immediately. If path resolution succeeds, it uses the source map to load file bytes. Successful loads become `DebuggerVisualizerFile::new`, while I/O failures emit `DebugVisualizerUnreadable`.

## Dependencies
The file depends on AST visiting, `rustc_attr_parsing::AttributeParser`, HIR attribute definitions, `rustc_expand::base::resolve_path`, the session source map, and the diagnostic type in `errors.rs`.

## Integration points
`provide` sets `providers.debugger_visualizers`. Codegen and metadata consumers can then query debugger visualizers without rewalking the AST. The pass runs over the pre-lowered AST, which keeps access to raw attributes and file paths.

## Risks
Visualizer collection is order-sensitive but deterministic because it follows AST order. A single path resolution error returns from the current check call, which may skip later visualizers on the same attribute list. File reading depends on source-map path handling, so remapping or virtual files can affect diagnostics and reproducibility.

## Test/build signals
Useful signals are UI tests for valid visualizer inclusion, unreadable paths, malformed paths, and deterministic metadata output. Build success requires the provider to be wired and `DebuggerVisualizerFile` contents to remain hashable/query-safe.
