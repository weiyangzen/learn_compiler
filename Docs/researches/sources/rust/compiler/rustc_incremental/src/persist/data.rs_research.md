# Research: sources/rust/compiler/rustc_incremental/src/persist/data.rs

## Purpose

`persist/data.rs` defines the serializable data shape used for incremental work product indexes. It is a small shared module used when saving and loading the list of codegen work products associated with dependency graph nodes.

## Important APIs/data structures

- `SerializedWorkProduct` contains:
  - `id: WorkProductId`, the dependency graph work-product identifier.
  - `work_product: WorkProduct`, the stored metadata describing saved output files.

The struct derives `Debug`, `Encodable`, and `Decodable`, so it can be written to and read from rustc's opaque serialization format.

## Control flow

There is no control flow in this file. `SerializedWorkProduct` is constructed by save-side code and decoded by load-side code.

On load, `persist/load.rs` decodes a `Vec<SerializedWorkProduct>` from `work-products.bin`, checks that each referenced saved file still exists in the incremental session directory, and either preserves the work product in the previous work product map or deletes dirty files.

## Dependencies

The file depends on `rustc_macros::{Decodable, Encodable}` for serialization derives and `rustc_middle::dep_graph::{WorkProduct, WorkProductId}` for the underlying compiler dep graph work-product types.

## Integration points

This data structure is shared by persistence code. It connects dep graph work-product IDs to file-level cache artifacts managed by `persist::work_product` and session directories managed by `persist::fs`.

The exact encoding is part of the incremental cache file content written after the generic header from `persist/file_format.rs`.

## Risks

Changing field order, field type, or derive behavior changes the on-disk encoding. The file-format header version is separate and conservative, but any structural change needs cache compatibility consideration. Incorrect work-product metadata can cause the compiler to reuse missing or stale codegen artifacts.

## Test/build signals

Build success verifies derive expansion and type availability. Runtime signals come from incremental compilation cache reuse: `load.rs` should decode work products successfully, missing files should be pruned, and `incremental_info` should report absent work product files when applicable.
