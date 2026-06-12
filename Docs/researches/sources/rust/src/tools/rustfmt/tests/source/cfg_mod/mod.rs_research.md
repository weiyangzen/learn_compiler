# Research: sources/rust/src/tools/rustfmt/tests/source/cfg_mod/mod.rs

## Purpose
cfg-mod rustfmt fixture that checks how cfg attributes on module declarations and target-specific module files are preserved.

## Important APIs/Data Structures
Declared Rust items: `mod sub_mod`, `mod wasm32`, `mod other`. Conditional forms present: `#[cfg_attr(feature = "foo", path = "foo.rs")]`, `#[cfg_attr(not(feture = "foo"), path = "bar.rs")]`, `#[cfg_attr(target_arch = "wasm32", path = "dir/dir1/dir2/wasm32.rs")]`, `#[cfg_attr(not(target_arch = "wasm32"), path = "dir/dir1/dir3/wasm32.rs")]`. Fixture metrics: 10 lines, 0 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
Module declarations and target-specific files form the flow: cfg attributes decide which module file is active, and rustfmt must format the reachable module syntax without losing the conditional structure.

## Dependencies
module declarations: `sub_mod`, `wasm32`, `other`; conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `cfg_mod/mod.rs`. Module-path resolution and cfg selection are the key integration points between this file and neighboring cfg_mod files.

## Risks
main risk is treating the file as production code and removing odd spacing that rustfmt needs as fixture input.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration.
