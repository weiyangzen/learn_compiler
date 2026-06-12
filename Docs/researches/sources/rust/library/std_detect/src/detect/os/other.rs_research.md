# Research: sources/rust/library/std_detect/src/detect/os/other.rs

## Purpose
This file provides a fallback runtime detector for Miri and unsupported OS/architecture combinations.

## Important APIs/Data Structures
It exposes `pub(crate) fn detect_features() -> cache::Initializer`.

## Control Flow
The function returns `cache::Initializer::default()`, meaning no runtime-only features are detected.

## Dependencies
It depends only on the shared cache initializer type.

## Integration Points
`detect/mod.rs` selects this module for Miri and for unsupported platform branches.

## Risks
The fallback intentionally produces false negatives for runtime-only features, but avoids unsupported syscalls or CPU instructions.

## Test/Build Signals
Build success on unsupported targets and Miri runs validate this conservative fallback.
