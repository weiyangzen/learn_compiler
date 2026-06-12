# Research: sources/rust/src/tools/rustfmt/tests/source/cfg_if/detect/os/linux/powerpc.rs

## Purpose
Architecture-specific Linux feature-detection fixture for powerpc that maps OS-reported capability bits or cpuinfo strings into Rust feature booleans.

## Important APIs/Data Structures
Declared Rust items: `fn check_for`, `fn detect_features`. Fixture metrics: 41 lines, 11 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
Detection is entered through a small public function, queries auxvec or cpuinfo helpers, maps raw platform bits/strings to feature booleans, and returns a cache-friendly feature structure.

## Dependencies
use imports: `crate::detect::{Feature, cache}`, `super::{auxvec, cpuinfo}`; conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `cfg_if/detect/os/linux/powerpc.rs`. The file mirrors cfg_if/std_detect-style module boundaries and integrates through cfg-selected OS/architecture detection modules.

## Risks
cfg-gated branches can silently diverge across targets, so formatting changes must preserve attributes and fallback behavior; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
