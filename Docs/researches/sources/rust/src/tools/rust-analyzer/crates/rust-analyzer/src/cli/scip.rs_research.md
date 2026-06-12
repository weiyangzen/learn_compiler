# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/scip.rs

## Purpose
This file implements the `scip` CLI command, exporting rust-analyzer's static index as a SCIP protobuf file with documents, occurrences, symbols, metadata, and external symbols.

## Important APIs/Data Structures
`flags::Scip::run` drives the export. `TokenSymbols` stores a SCIP symbol string, optional enclosing symbol, and whether the symbol represents an inherent impl. `SymbolGenerator` maps `TokenId` values to symbol data and manages document-local local-symbol numbering. Helpers convert text ranges, file paths, symbol kinds, and rust-analyzer monikers to SCIP types.

## Control Flow
The command loads optional JSON config, builds a rust-analyzer config, loads the workspace with cache prefill, computes `StaticIndex`, and iterates indexed files. For each file under the workspace root it creates occurrences and definition symbol information, tracking emitted/referenced token IDs and duplicate nonlocal symbols. It then creates external symbol information for referenced definitions outside emitted documents, reports duplicate-symbol warnings, writes `index.scip` or the requested output path, and reports elapsed time.

## Dependencies
It depends on `scip`, `ide::StaticIndex`, rust-analyzer config/loading APIs, VFS, line-index utilities, `rustc_hash`, `serde_json`, `num_cpus`, and tracing.

## Integration Points
This exporter bridges rust-analyzer semantic indexing to SCIP-compatible code intelligence tools. It uses rust-analyzer monikers and package metadata to construct stable global symbols and local symbols enclosed by global definitions.

## Risks
Duplicate symbol handling is explicitly incomplete for known nested-definition and example-binary cases. `break` on a referenced token without a definition can stop external-symbol collection early. Relative path stripping excludes files outside the workspace root. Local symbol numbering is reset per document and cached by token ID, so token ordering assumptions matter.

## Test/Build Signals
The module includes unit tests for symbol generation across imports, operators, traits, fields, parameters, locals, documentation, and enclosing ranges. Runtime signals include duplicate-symbol warnings, output file creation, and elapsed-time messages.
