# Research: sources/mold/third-party/blake3/src/guts.rs

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/src/guts.rs`
- Purpose: deprecated low-level Rust API that re-exports internal chunk/tree mechanics in a simpler form.
- Important symbols: `pub use crate::{BLOCK_LEN, CHUNK_LEN};`, wrapper `ChunkState`, methods `new`, `len`, `update`, `finalize`, and free function `parent_cv`.
- Dependencies: internal crate types/functions like `crate::ChunkState`, `crate::IV`, `crate::platform::Platform::detect()`, and `crate::parent_node_output`.
- Integration role: compatibility shim for advanced callers who previously used internal-ish primitives, now superseded by `hazmat`.
- Risks: every method performs platform detection internally, so behavior is tied to current runtime backend selection rather than a stable portable semantics contract. The deprecation note suggests future removal or reduced maintenance.
- Study notes: useful for understanding how the public crate exposes tree-hash internals without exposing the full internal types directly.
