# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_node_handle.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_node_handle.h`
- Purpose: internal node-handle support for map/set extract/merge-style APIs.
- Important symbols: `node_handle_accessor`, `node_handle_base<Value, Node, Allocator>`, `node_handle<Key, Value, Node, Allocator>`, and the set specialization `node_handle<Key, Key, Node, Allocator>`.
- Dependencies/integration: depends on allocator traits helpers and on `Node` exposing `storage()` and `value()`. `node_handle_accessor` bypasses namespace-versioning friction by centralizing privileged access.
- ABI/implementation notes: ownership is RAII-based; destruction explicitly destroys stored value then deallocates rebound `node`. Move assignment destroys current node before stealing.
- Risks: allocator correctness is critical. `key()`/`value()`/`mapped()` use `const_cast` to provide mutable references from logically-owned handles, matching standard node-handle semantics but making empty-handle assertions important.
