# Research: sources/rustup/src/cli.rs

## Purpose

`cli.rs` is the root module declaration file for rustup's CLI layer. It exposes the submodules used by the executable entry point and keeps internal helper modules private where possible.

## Important APIs and Data Structures

- Public modules: `log`, `common`, `errors`, `proxy_mode`, `rustup_mode`, `self_update`, and `setup_mode`.
- Private modules: `help`, `job`, `markdown`, and `topical_doc`.
- `#[macro_use] pub mod log;` makes logging-related macros or exported symbols available to sibling code.

## Control Flow

This file has no runtime control flow. Its compile-time role is to define the namespace that `sources/rustup/src/bin/rustup-init.rs` imports for mode dispatch and that CLI submodules use for shared helpers.

## Dependencies

Dependencies are the modules it names. Within this work item, the listed modules include common CLI helpers, errors, help text, job handling, markdown rendering, proxy dispatch, rustup command mode, and self-update code.

## Integration Points

The entry point imports `rustup::cli::{common, log, proxy_mode, rustup_mode, setup_mode}` from this module. `self_update` is also used from CLI command handling and, on Windows, executable-name cleanup handling.

## Risks

Changing module visibility can expose internal APIs or break imports elsewhere. Removing `#[macro_use]` or changing module order may affect macro availability. Private modules such as `help`, `job`, and `markdown` are intentionally hidden implementation details for higher-level CLI modes.

## Test and Build Signals

The main signal is crate compilation: unresolved imports or visibility mistakes surface immediately. CLI mode, setup mode, proxy mode, self-update, and help rendering tests indirectly validate that these module declarations still match the expected public surface.
