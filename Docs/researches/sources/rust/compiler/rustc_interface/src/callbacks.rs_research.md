# Research: sources/rust/compiler/rustc_interface/src/callbacks.rs

## Purpose
This file installs global callbacks that let lower-level crates access current compiler context when they cannot directly depend on `rustc_middle`. The callbacks track span parents, diagnostics, feature usage, and formatted `DefId` debug output.

## Important APIs/Data Structures
`setup_callbacks` swaps callback function pointers into `rustc_span`, `rustc_hir`, `rustc_errors`, and `rustc_feature`. Helper functions include `track_span_parent`, `track_diagnostic`, `track_feature`, and `def_id_debug`.

## Control Flow
Each callback reads the optional thread-local implicit context. Span tracking records dependency reads only when dependency tracking is allowed. Diagnostic tracking records diagnostics in the current query and temporarily ignores dependency tracking while emitting. Feature tracking records or reads query side effects for used feature symbols. `def_id_debug` prints the raw `DefId` and, when a type context is available, appends the debug path.

## Dependencies
The file depends on TLS and dependency graph types from `rustc_middle`, diagnostics from `rustc_errors`, symbols from `rustc_span`, and `fmt`.

## Integration Points
`run_compiler` calls `setup_callbacks` during compiler startup. Lower-level crates call the swapped callbacks through their own global hooks without depending on `rustc_interface`.

## Risks
Callbacks must be safe when no `TyCtxt` is present and fall back gracefully. Dependency tracking mode changes are delicate; recording diagnostics or features under the wrong task dependency mode can poison incremental compilation.

## Test/Build Signals
Signals include incremental compilation tests, diagnostics emitted inside queries, feature-gate tracking tests, and debug output involving `DefId`. Build failures catch callback signature drift.
