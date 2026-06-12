# Research: sources/rust/src/tools/rustfmt/tests/source/cfg_mod/dir/dir1/dir3/wasm32.rs

## Purpose
cfg-mod rustfmt fixture that checks how cfg attributes on module declarations and target-specific module files are preserved.

## Important APIs/Data Structures
Declared Rust items: `fn wasm32`. Fixture metrics: 6 lines, 0 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
Module declarations and target-specific files form the flow: cfg attributes decide which module file is active, and rustfmt must format the reachable module syntax without losing the conditional structure.

## Dependencies
conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `cfg_mod/dir/dir1/dir3/wasm32.rs`. Module-path resolution and cfg selection are the key integration points between this file and neighboring cfg_mod files.

## Risks
main risk is treating the file as production code and removing odd spacing that rustfmt needs as fixture input.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
