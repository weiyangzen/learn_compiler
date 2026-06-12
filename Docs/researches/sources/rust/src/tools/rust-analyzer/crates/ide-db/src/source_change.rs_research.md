# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/source_change.rs

## Purpose

`source_change.rs` defines the edit package that rust-analyzer sends from server-side assists/refactors to clients. It is the counterpart to VFS input changes: it groups text edits, snippet metadata, annotations, file-system operations, and optional post-apply commands into one `SourceChange`.

## Important APIs and Data Structures

`ChangeAnnotationId` and `ChangeAnnotation` label edits that may need client confirmation. `SourceChange` contains per-file `(TextEdit, Option<SnippetEdit>)`, `FileSystemEdit`s, a snippet flag, annotation storage, and the next annotation id. It offers insertion, merge, extension, conversion from edit maps, and lookup helpers.

`SnippetEdit` stores snippet index/range pairs, builds them from `Snippet` values, validates disjoint ranges, applies snippet syntax (`$0`, `${1:...}`) to text, and exposes raw edit ranges. `SourceChangeBuilder` is the mutable construction helper with a current `TextEditBuilder`, file id, accumulated `SourceChange`, optional `Command`, `SyntaxEditor`s, syntax annotations, optional mutable-tree diffing, and snippet placement state. `FileSystemEdit` covers create, move file, and move directory. `Snippet`, `AnnotationSnippet`, and private `PlaceSnippet` describe tabstops and placeholders.

## Control Flow

Callers usually create `SourceChangeBuilder::new(file_id)`, add textual edits directly or through `SyntaxEditor`, add file-system operations and snippets when needed, switch files with `edit_file`, and call `finish`. `finish` calls `commit`, which drains syntax editors, resolves snippet annotations in edited trees, computes syntax tree diffs via `syntax_helpers::tree_diff::diff`, merges direct text edits, applies mutable-tree diffs, and inserts final per-file edits into the `SourceChange`.

When multiple edits target the same file, `SourceChange::insert_source_and_snippet_edit` unions non-overlapping text edits and rejects overlapping snippet edits through `never!` diagnostics. Snippet numbering treats the last or only snippet as `$0`, earlier placeholders as `$1`, `$2`, and so on, then sorts ranges by start offset before validation.

## Dependencies

The module depends on local `text_edit::{TextEdit, TextEditBuilder}`, `assists::Command`, `SnippetCap`, and `syntax_helpers::tree_diff::diff`. It uses `base_db::AnchoredPathBuf`, `span::FileId`, `syntax` nodes/tokens/ranges and `SyntaxEditor`, `nohash_hasher::IntMap`, `rustc_hash::FxHashMap`, `itertools`, `stdx::{never, always}`, and `macros::UpmapFromRaFixture`.

## Integration Points

This is the shared output format for assists, code actions, refactors, file creation/move assists, rename-style edits, and LSP snippet-capable edits. It integrates with syntax editing by converting tree changes into text edits, and with client UX through commands such as trigger parameter hints and rename.

## Risks

The main risk is overlapping edits: text edit union failures and multiple snippet edits for one file are reported but can still indicate broken assist logic. Snippet ranges are sensitive to post-edit tree ranges and must remain disjoint. `SourceChangeBuilder` commits pending state when switching files, so callers must not assume direct edits and syntax editors are independent. File-system edits are queued separately from text edits and need downstream clients to apply them consistently.

## Test and Build Signals

There are no local tests in this file. Build signals are successful compilation of `ide-db` and downstream assist tests that compare generated `SourceChange`s. Focused behavioral signals include applying builder output to text, verifying snippet placeholders, ensuring syntax-editor diffs are minimal enough for assists, and checking create/move file actions through LSP code-action tests.
