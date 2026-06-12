# Research: sources/rust/src/bootstrap/defaults/bootstrap.library.toml

## Purpose
This default profile targets standard library and documentation contributors. It shortens the feedback loop by keeping stages low and avoiding compiler rebuild assumptions.

## Important APIs/Data Structures
The `[build]` table sets `bench-stage = 1` and `test-stage = 1`. The `[rust]` table enables `incremental`, sets `lto = "off"`, and currently sets `download-rustc = false` with a FIXME noting breakage. `[llvm]` sets `download-ci-llvm = true`.

## Control Flow
When selected as a bootstrap profile, `bootstrap.py` appends these defaults to user configuration so user keys can override them.

## Dependencies
It depends on bootstrap's profile default loading and config schema for build stages, incremental compilation, LTO, rustc download, and LLVM download.

## Integration Points
The profile integrates with `x.py test library/...`, doc workflows, and standard-library iteration where rebuilding rustc is usually unnecessary.

## Risks
The file documents that `download-rustc` is currently disabled because it is broken, which reduces the intended speed advantage. Stage choices may be insufficient for tests requiring later-stage compiler behavior.

## Test/Build Signals
Signals include successful stage1 library tests/benches, incremental rebuild behavior, and CI LLVM download use when appropriate. Failures around precompiled rustc would relate to the noted `download-rustc` issue.
