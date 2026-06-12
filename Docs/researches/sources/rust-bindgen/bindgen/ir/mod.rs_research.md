# Research: sources/rust-bindgen/bindgen/ir/mod.rs

## Purpose
`mod.rs` declares bindgen's IR module tree. Its documentation states the IR's role: parsing C/C++ builds this intermediate representation, and code generation emits Rust from it.

## Important APIs/data structures
- The file enables `#![deny(clippy::missing_docs_in_private_items)]` for the IR module.
- It declares child modules: `analysis`, `annotations`, `comment`, `comp`, `context`, `derive`, `dot`, `enum_ty`, `function`, `int`, `item`, `item_kind`, `layout`, `module`, `objc`, `template`, `traversal`, `ty`, and `var`.

## Control flow
- Rust module loading starts here for `crate::ir`.
- There is no runtime logic in this file; control flow is structural through module visibility.

## Dependencies
This file has no imports, but it establishes the compilation boundary for all IR submodules.

## Integration points
- Other crate modules import IR types through the modules declared here.
- The private-documentation lint applies to all submodules, forcing internal IR structures and methods to remain documented.

## Risks
- Adding a new IR source file requires declaring it here or it will not compile into the crate.
- Removing or renaming modules here breaks all upstream imports.
- The strict missing-docs lint can turn otherwise valid internal additions into build failures.

## Test/build signals
- `cargo check`/`cargo test` are the relevant signals; there is no local unit test.
- Missing module declarations, stale module names, or undocumented private items surface as compile or clippy failures.
