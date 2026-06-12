# Research: sources/rust/compiler/rustc_metadata/src/lib.rs

## Purpose

This is the crate root for `rustc_metadata`. It declares unstable feature gates, internal modules, public modules, and re-exports the crate's main metadata, crate-loading, filesystem, and native-library APIs.

## Important APIs/data structures

Public re-exports include `rmeta::provide`, `creader::{DylibError, load_symbol_from_dylib}`, `fs::{METADATA_FILENAME, emit_wrapper_file}`, native library search/collection helpers, and `rmeta::{EncodedMetadata, METADATA_HEADER, encode_metadata, rendered_const}`.

Modules include private `dependency_format`, `eii`, `foreign_modules`, `native_libs`, and `rmeta`, plus public `creader`, `errors`, `fs`, and `locator`.

## Control flow

The file itself has no runtime control flow. It defines the compilation surface for the crate and exposes selected symbols to other compiler crates.

## Dependencies

Feature gates include `gen_blocks`, `proc_macro_internals`, `trusted_len`, `min_specialization`, and others used by submodules. The module graph depends on sibling files in `rustc_metadata/src`.

## Integration points

Other rustc crates import crate metadata providers and helpers through these re-exports. Query provider registration enters through `provide`.

## Risks

Changing visibility or re-exports can break downstream compiler crates. Feature gate changes must match actual submodule usage and current compiler capabilities.

## Test/build signals

`cargo check -p rustc_metadata` is the direct signal. Full compiler builds validate that exported APIs remain available to dependents.
