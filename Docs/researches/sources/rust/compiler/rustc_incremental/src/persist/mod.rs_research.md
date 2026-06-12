# Research: sources/rust/compiler/rustc_incremental/src/persist/mod.rs

## Purpose

`persist/mod.rs` is the module root for incremental persistence. It groups the implementation files that load, save, validate, and manage on-disk incremental compilation state, and it defines the public surface that the crate root re-exports.

## Important APIs/data structures

The module declares:

- `clean`
- `data`
- `file_format`
- `fs`
- `load`
- `save`
- `work_product`

It re-exports:

- `fs::{finalize_session_directory, in_incr_comp_dir, in_incr_comp_dir_sess}`
- `load::{load_query_result_cache, setup_dep_graph}`
- `save::save_work_product_index`
- `work_product::copy_cgu_workproduct_to_incr_comp_cache_dir`

It also exposes `save::save_dep_graph` as `pub(crate)` for use by `lib.rs::provide`.

## Control flow

There is no runtime control flow in this file. Its effect is compile-time module organization and visibility control. The top-level documentation states the persistence pass dumps the dependency graph in incremental mode and hashes HIR nodes.

## Dependencies

This module depends on its child modules. In the listed subset, `clean`, `data`, `file_format`, `fs`, and `load` are visible; `save` and `work_product` are declared and re-exported but are outside this work item's source list.

## Integration points

`src/lib.rs` imports this module and publicly re-exports most of the selected APIs. Other compiler code uses the crate-level exports for session directory paths, dependency graph setup, query cache loading, finalization, and work-product handling.

The module boundary hides implementation details like file names, header validation, clean assertion visitors, and load result handling while exposing only the operations needed by the rest of the compiler.

## Risks

Changing visibility here can break consumers or accidentally expose internal persistence details. Removing a module declaration breaks sibling module references. Because `save` and `work_product` are outside this report subset but included in the module root, edits here must account for their APIs as well.

The documentation mentions HIR hashing, but the concrete hashing behavior is not in this listed file set; readers should treat this module as the organizational boundary, not the full implementation.

## Test/build signals

Build success validates module declarations and re-export paths. Runtime behavior is tested through the re-exported functions: `setup_dep_graph`, `load_query_result_cache`, `finalize_session_directory`, work product saving/copying, and dep graph saving through the provider hook.
