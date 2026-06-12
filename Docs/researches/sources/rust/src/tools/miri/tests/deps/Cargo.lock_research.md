# Research: sources/rust/src/tools/miri/tests/deps/Cargo.lock

## Purpose
This lockfile pins the dependency graph for a dependency fixture. It keeps cargo-miri or Miri dependency tests reproducible by recording exact package versions and checksums.

## Important APIs/Data Structures
The important data structures are Cargo `[[package]]` records. This file contains 85 parsed package names; early entries include `anyhow`, `bitflags`, `bumpalo`, `bytes`, `cfg-if`, `equivalent`, `errno`, `fastrand`, `foldhash`, `futures`, `futures-channel`, `futures-core`, `futures-io`, `futures-macro`, `futures-sink`, `futures-task`, `futures-util`, `getrandom`, `getrandom`, `getrandom`.

## Control Flow
Cargo reads the lockfile during dependency resolution before compilation. The file has no runtime control flow, but it fixes which crate versions are compiled for host build scripts, proc macros, dev dependencies, and target code.

## Dependencies
Depends on Cargo lockfile format and the package registry/path entries captured in the file. It indirectly affects all fixture crates that rely on the locked dependency graph.

## Integration Points
Integrated by Miri compiletest dependency handling as a reproducibility input. It ensures test output changes are caused by cargo-miri or Miri behavior rather than dependency version churn.

## Risks
Regenerating the lockfile can change versions, checksums, or transitive packages and make reference output or build behavior unstable. Removing it would weaken reproducibility for this fixture.

## Test/Build Signals
A successful build with the locked graph is the main signal. Cargo-miri tests that compare stdout/stderr reference files are sensitive to dependency graph changes recorded here.
