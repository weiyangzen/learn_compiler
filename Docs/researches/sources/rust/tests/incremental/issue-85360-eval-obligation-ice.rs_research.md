# Research: sources/rust/tests/incremental/issue-85360-eval-obligation-ice.rs

## Purpose
Incremental compiler regression fixture for `issue-85360-eval-obligation-ice`.

## Important APIs/Data Structures
- `struct DerefWrap`
- `type Target`
- `fn deref`
- `struct Storage`
- `type ReadStorage`
- `trait Component`
- `type Storage`
- `struct VecStorage`
- `struct Pos`
- `struct GenericComp`
- `struct ReadData`
- `trait System`
- `type SystemData`
- `fn run`
- `struct Sys`
- `trait ParJoin`
- `fn par_join`
- `trait SystemData`

## Control Flow
- `for` appears 8 times
- `unsafe` appears 2 times
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use core::any::Any`
- `use core::marker::PhantomData`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2`; `[bpass1] compile-flags: --crate-type=lib -Zassert-incr-state=not-loaded`; `[bpass2] compile-flags: --crate-type=lib -Zassert-incr-state=loaded`; `edition: 2021`; `ignore-backends: gcc`.

## Risks
- Unsafe or target-specific constructs require the listed compiletest target gates.

## Test/Build Signals
- directive `revisions: bpass1 bpass2`
- directive `[bpass1] compile-flags: --crate-type=lib -Zassert-incr-state=not-loaded`
- directive `[bpass2] compile-flags: --crate-type=lib -Zassert-incr-state=loaded`
- directive `edition: 2021`
- directive `ignore-backends: gcc`

