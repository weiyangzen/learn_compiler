# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/mod.rs

## Purpose
This module file declares the floating-point intrinsic implementation submodules.

## Important APIs/Data Structures
It publicly exposes `add`, `cmp`, `conv`, `div`, `extend`, `mul`, `pow`, `sub`, and `trunc`.

## Control Flow
There is no runtime control flow; Rust module resolution loads the listed submodules and exposes their public intrinsic symbols.

## Dependencies
It depends on the presence of the sibling Rust files named by each `pub mod` declaration.

## Integration Points
Other crate modules and tests import symbols through paths such as `compiler_builtins::float::add::__addsf3` and `compiler_builtins::float::conv::__fixsfsi`.

## Risks
Removing or renaming a module here breaks public test imports and intrinsic registration. Adding a module without corresponding cfg/test coverage can leave symbols unvalidated.

## Test/Build Signals
Any missing module fails compilation. The broader `builtins-test` suite confirms that declared submodules expose expected intrinsics.
