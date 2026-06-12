# Research: sources/rust/src/tools/miri/src/shims/unix/linux/mod.rs

## Purpose
This module file declares Linux-specific Unix shim submodules.

## Important APIs and Data Structures
It exposes `foreign_items` and `mem` as public modules. It defines no functions or data structures itself.

## Control Flow
There is no runtime control flow. The declarations make Linux-specific foreign item dispatch and `mremap` support available to the broader Unix shim tree.

## Dependencies
The file depends only on sibling modules `foreign_items.rs` and `mem.rs`.

## Integration Points
`unix/foreign_items.rs` imports and dispatches to `linux::foreign_items` for Linux targets. `linux/foreign_items.rs` imports `linux::mem` for `mremap`.

## Risks
The main risk is structural: removing or renaming one of these module declarations breaks Linux-specific Miri shim compilation.

## Test and Build Signals
Linux-target builds are the primary signal. Any missing or uncompilable declared module fails during compilation before runtime tests execute.
