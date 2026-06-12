# Research: sources/rust/compiler/rustc_incremental/src/persist/work_product.rs

## Purpose

This file saves and deletes incremental compilation work-product files, especially codegen-unit artifacts, so later compiler sessions can reuse them from the incremental cache directory.

## Important APIs/Data Structures

`copy_cgu_workproduct_to_incr_comp_cache_dir` is the main save path. It accepts a session, CGU name, extension/path pairs, and a list of already-known hard links. It returns `Option<(WorkProductId, WorkProduct)>`. `delete_workproduct_files` removes every saved file associated with a `WorkProduct`.

## Control Flow

The copy function exits immediately when incremental compilation is disabled. For each `(ext, path)`, it builds a cache filename as `{cgu_name}.{ext}`, skips copying if `known_links` already contains the target path, otherwise calls `link_or_copy`. Successful files are inserted into the `UnordMap` of saved files; copy failures emit warnings but do not abort. Deletion iterates saved files in stable sorted order and emits warnings on removal failures.

## Dependencies

The file depends on `rustc_fs_util::link_or_copy`, `rustc_middle::dep_graph::{WorkProduct, WorkProductId}`, `rustc_session::Session`, unordered map storage, path helpers from `persist::fs`, and local incremental persistence diagnostics.

## Integration Points

It is called by codegen/incremental persistence to stage CGU outputs and by `save_work_product_index` to clean obsolete outputs. Saved file names are relative to the incremental compilation directory.

## Risks

Failures to copy or delete are warnings, so stale or missing artifacts can persist until later validation. Filename construction assumes `cgu_name` and extensions remain collision-free in the cache directory.

## Test/Build Signals

No tests are local to this file. Build signals are incremental reuse behavior, warning diagnostics for copy/delete failures, and work-product index consistency checked by surrounding persistence code.
