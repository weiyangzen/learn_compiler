# Research: sources/rust/src/librustdoc/formats/renderer.rs

## Purpose

This file defines the common rendering driver for rustdoc output formats. It abstracts over HTML and JSON backends with `FormatRenderer`, performs crate item traversal, and invokes renderer lifecycle hooks under rustc profiling.

## Important APIs and Data Structures

- `FormatRenderer<'tcx>` is the core backend trait. It defines `DESCR`, `RUN_ON_MODULE`, `NON_STATIC_FILE_EMIT_TYPE`, `ModuleData`, and hooks for saving/restoring module state, rendering items/modules, and finalizing output.
- `run_format` initializes a renderer through a backend-provided closure, checks whether non-static files should be emitted, traverses the crate, then calls `after_krate`.
- `run_format_inner` recursively walks `clean::Item` trees and dispatches to `mod_item_in`, `item`, and `mod_item_out`.

## Control Flow

`run_format` records the target emit flag, profiles renderer construction, and returns early if the requested emit type is disabled. Traversal treats modules specially when `RUN_ON_MODULE` is true: it enters the module, recursively visits children while saving/restoring renderer module state around each child, then exits the module. Non-module named items are rendered through `item`.

## Dependencies

The renderer driver depends on `clean::Crate` and `clean::Item`, `RenderOptions`, `EmitType`, `Cache`, `TyCtxt`, `SelfProfilerRef`, and rustdoc `Error`. It is format-neutral except for backend trait constants and hooks.

## Integration Points

- `lib.rs` calls `formats::run_format` through `run_renderer`.
- HTML implements module-aware traversal with module state.
- JSON sets `RUN_ON_MODULE` to false and flattens nested items inside its own `item` handling.
- `RenderOptions.emit` gates whether backend output should be produced.

## Risks

The traversal currently relies on implicit conditions such as `item.name.is_some()` and special-cases extern crates. Backend hooks must preserve state correctly around recursive module traversal or sibling items can inherit stale module context. Changing `RUN_ON_MODULE` semantics would significantly affect JSON and HTML output shape.

## Test and Build Signals

HTML and JSON rustdoc output tests validate traversal. Profiling labels provide runtime observability. Build failures catch trait implementation drift when `FormatRenderer` changes.
