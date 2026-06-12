# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/mem_docs.rs

## Purpose

`mem_docs.rs` tracks documents whose current contents are owned by the language client rather than by the filesystem. These are the files opened with `textDocument/didOpen` and removed on `textDocument/didClose`; their in-memory bytes and versions can differ from disk.

## Important APIs/Data Structures

- `MemDocs` wraps `FxHashMap<VfsPath, DocumentData>` and an `added_or_removed` flag.
- `DocumentData` stores the LSP document `version: i32` and raw normalized `data: Vec<u8>`.
- `MemDocs::contains`, `get`, `get_mut`, and `iter` expose document membership and data access.
- `MemDocs::insert` and `remove` update the key set and return `Err(())` on duplicate insert or missing remove.
- `MemDocs::take_changes` returns and clears the `added_or_removed` flag.
- `DocumentData::new` constructs document snapshots.

## Control Flow

The client opens a document, notification handling inserts a `VfsPath -> DocumentData` entry, and `added_or_removed` becomes true. Subsequent document changes mutate the existing `DocumentData` through `get_mut` without setting `added_or_removed`, because only membership changes require broader project/test/diagnostic refresh logic. Closing a document removes the entry and sets the flag again.

The main loop calls `take_changes` after `process_changes`; a true result means the set of client-owned files changed and downstream diagnostics/test explorer refresh logic may need to run.

## Dependencies

This file depends only on `rustc_hash::FxHashMap`, `vfs::VfsPath`, and `std::mem`. It is intentionally small and independent so other state-management code can use it without pulling in LSP types directly.

## Integration Points

`main_loop.rs` uses `mem_docs` to avoid overwriting client-owned files with VFS loader updates. Diagnostics publication reads `DocumentData.version` to attach a version to published diagnostics. Open-document iteration drives diagnostics and test discovery subscriptions.

Notification handlers for open/change/close document lifecycle are the expected writers. VFS and analysis code consume the resulting content through `GlobalState` processing rather than by reading from this module directly.

## Risks

The `added_or_removed` flag intentionally ignores content mutations. Code that needs to react to every text change must use other change-processing signals, not `take_changes`.

`insert` and `remove` set `added_or_removed` before they know whether the operation succeeds. Failed duplicate opens or missing closes still mark the key set as changed from the perspective of `take_changes`, which may cause extra refresh work.

Raw `Vec<u8>` data assumes upstream notification code handles text encoding and normalization consistently. Incorrect versions or data updates can make diagnostics and edits stale from the client perspective.

## Test/Build Signals

There are no in-file tests. Coverage should come from document lifecycle tests for didOpen/didChange/didClose, diagnostics version tests, and VFS synchronization tests that verify disk updates do not replace open document contents.
