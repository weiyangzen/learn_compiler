# Research: sources/rust/library/std/src/os/vxworks/mod.rs

## Purpose
This is the root module for VxWorks-specific `std::os` extensions.

## Important APIs/Data Structures
It publicly exposes `fs` and `raw`, marks the module stable under `raw_ext`, and forbids unsafe operations inside unsafe functions.

## Control Flow
There is no runtime control flow; it only declares the platform module tree.

## Dependencies
It depends on sibling `fs.rs` and `raw.rs` and the target cfg that selects the VxWorks `std::os` namespace.

## Integration Points
This module makes `std::os::vxworks::fs` and `std::os::vxworks::raw` available to platform-specific code.

## Risks
Module visibility is the main risk. Making `raw` public preserves deprecated raw compatibility but continues exposing aliases that should not be expanded as new API.

## Test/Build Signals
VxWorks target compilation and rustdoc generation confirm that the module tree and stability annotations are valid.
