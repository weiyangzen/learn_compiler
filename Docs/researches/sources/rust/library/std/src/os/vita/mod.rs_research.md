# Research: sources/rust/library/std/src/os/vita/mod.rs

## Purpose
This is the root module for Vita-specific `std::os` extensions.

## Important APIs/Data Structures
It publicly exposes `fs` and keeps `raw` crate-visible. The module is stable under `raw_ext` and forbids unsafe operations inside unsafe functions.

## Control Flow
There is no runtime logic. It only wires the Vita submodules into the `std::os::vita` namespace.

## Dependencies
It depends on sibling modules `fs.rs` and `raw.rs`, plus rustdoc/stability attributes inherited by platform module compilation.

## Integration Points
`std::os::vita::fs` becomes the public metadata extension surface. `raw` supports internal or re-exported raw type use by platform code.

## Risks
Because this module is pure wiring, the main risk is accidentally exposing or hiding submodules in a way that changes the platform API. The `raw` module is crate-visible, not public.

## Test/Build Signals
The key signal is that Vita target builds resolve the module tree and rustdoc emits the expected platform namespace.
