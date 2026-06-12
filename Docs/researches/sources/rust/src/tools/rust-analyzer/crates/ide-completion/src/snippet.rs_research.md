# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/snippet.rs

## Purpose

`snippet.rs` defines user-configured prefix and postfix snippets for completions. It validates snippet definitions, stores trigger/scope/description/required import data, resolves required paths in the current completion context, and expands `${receiver}` differently for prefix and postfix snippets.

## Important APIs/Data Structures

- `SnippetScope` describes applicability: `Item`, `Expr`, or `Type`.
- `Snippet` stores prefix and postfix triggers, scope, optional description, snippet body, and required `ModPath`s.
- `Snippet::new` validates triggers and converts raw settings into a `Snippet`.
- `Snippet::imports` resolves required paths to optional `LocatedImport` edits.
- `snippet()` replaces `${receiver}` with `$0`; `postfix_snippet(receiver)` replaces it with the receiver expression.

## Control Flow

Construction rejects snippets with no triggers. `validate_snippet` converts `requires` strings into plain `ModPath`s, joins body lines with newlines, and trims descriptions to the first line. At completion time, `imports` calls `import_edits`, which resolves each required path in the current scope and asks the module for an insertable use path. If any requirement cannot resolve, the snippet is considered inapplicable.

## Dependencies

The file depends on HIR `ModPath`, `Name`, and `Symbol`, `LocatedImport`, `CompletionContext`, and `itertools::join`. It relies on `CompletionConfig` fields through the context for import prefix and path-finding behavior.

## Integration Points

Configured snippets are consumed by normal snippet completion and postfix completion producers outside this file. Required imports integrate with the same resolve-edit mechanism as auto-import completions.

## Risks

- `requires` path parsing is simple `::` splitting into plain paths; malformed settings are not deeply validated here.
- A single unresolved requirement suppresses the whole snippet.
- `${receiver}` becomes `$0` for prefix snippets, which can interact with other tabstops in user-provided bodies.
- Import insertion only occurs when the found path length is greater than one, so in-scope requirements do not add edits.

## Test/Build Signals

This file has no inline tests. Signals come from snippet and postfix completion tests elsewhere in the crate, especially custom snippet applicability, required imports, receiver substitution, and scope filtering.
