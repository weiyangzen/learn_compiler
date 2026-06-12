# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/typing.rs

## Purpose
This module implements synchronous on-typing assists for Rust editing. It reacts to a small set of trigger characters and returns `SourceChange` edits for common typing patterns such as completing delimiters, adding semicolons, indenting call chains, pairing closure pipes, wrapping trait object return positions, and spacing return arrows.

## Important APIs and Data Structures
`TRIGGER_CHARS` defines the LSP trigger set: `.`, `=`, `<`, `>`, `{`, `(`, `|`, and `+`. `on_char_typed` is the entry point, returning a `SourceChange`. `ExtendedTextEdit` wraps a `TextEdit` with an `is_snippet` flag, though this file currently produces non-snippet edits. Helpers include `on_opening_delimiter_typed`, `on_delimited_node_typed`, `on_eq_typed`, `on_dot_typed`, `on_left_angle_typed`, `on_pipe_typed`, `on_plus_typed`, and `on_right_angle_typed`.

## Control Flow
The entry point rejects non-trigger characters, determines the file edition from relevant crates, parses the file through an `EditionedFileId`, verifies the typed character is actually at the reported offset, and dispatches by character. Opening delimiter handling removes the just-typed delimiter, reparses to get a cleaner AST, then either wraps an expression/pattern/type or handles use-tree and generic-angle special cases. `=` handling tries let statements, assignment statements, and assignment-to-equality cleanup. Dot handling computes current and target indentation from call-chain structure. Other handlers inspect narrow AST contexts and synthesize simple insertions or paired edits.

## Dependencies
The module relies on `syntax` AST node casting, token lookup, reparsing, `IndentLevel`, `TextRange`, and `TextSize`; on `ide_db` for file positions, relevant crates, and text edits; on HIR edition data; and on `SourceChange` for IDE-facing edits. It also re-exports the `on_enter` submodule.

## Integration Points
The trigger list must stay synchronized with LSP server capabilities. Edits are applied synchronously while the user types, so the implementation is intentionally local and syntax-driven. The output path is `SourceChange::from_text_edit`, and clients rely on the offsets being calculated against the file text after the typed character has already been inserted.

## Risks
On-typing assists are latency-sensitive; expensive semantic work would harm editor responsiveness. Offset assumptions are strict, and stale client positions cause a no-op via the character check. Reparse-based delimiter logic can be fragile around syntax errors, attributes, macros, and edition-specific parsing. Semicolon insertion must avoid changing expression meaning, so the helper includes newline and error-node guards.

## Test/Build Signals
The in-file test module contains many cursor-fixture cases for each trigger character and no-op behavior. Important build signals are typing tests in the `ide` crate and any compile failures from AST API changes. Since this path is synchronous, performance regressions should be watched even when correctness tests pass.
