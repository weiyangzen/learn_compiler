# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/unresolved_references.rs

## Purpose
This file implements the `unresolved-references` CLI command, which reports name references that rust-analyzer cannot classify in non-library project code.

## Important APIs/Data Structures
`flags::UnresolvedReferences::run` spawns a larger-stack thread and calls `run_`. `find_unresolved_references` filters raw unresolved references against inactive-code diagnostics. `all_unresolved_references` walks syntax and uses `NameRefClass::classify` after macro descent.

## Control Flow
The command loads a project with configurable build-script/proc-macro behavior, creates `Semantics`, traverses all non-library modules, and processes each file once. For each unresolved reference outside inactive code and outside attributes, it prints `path:line:col: text`.

## Dependencies
It depends on HIR diagnostics, semantic analysis, source database APIs, `load_cargo`, `project_model`, `parser::SyntaxKind`, `syntax` AST traversal, VFS file IDs, and `rustc_hash`.

## Integration Points
This command combines syntax traversal, macro expansion descent, semantic name classification, and inactive-code diagnostics to produce a focused unresolved-reference scan.

## Risks
The command only reports local source roots and skips library roots. Macro descent requires an exact single mapping, so complex macro cases may be missed. Attribute references are ignored due to known unresolved-attribute noise. Some `unwrap()` calls assume analysis operations succeed.

## Test/Build Signals
Runtime output on stdout lists unresolved references; stderr reports file processing and scan completion. There are no local unit tests.
