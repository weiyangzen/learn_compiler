# Research: sources/rust/src/tools/compiletest/src/util/tests.rs

## Purpose
This file unit-tests the `Utf8PathBufExt::with_extra_extension` helper from `util.rs`.

## Important APIs/Data Structures
- `Utf8PathBufExt` is imported through `super::*`.
- `Utf8PathBuf` test values verify extension appending behavior.

## Control Flow
The test constructs `foo.rs` paths and checks that appending `stderr` or `.stderr` both produce `foo.rs.stderr`, while appending an empty extension returns the original path unchanged.

## Dependencies
The file depends on `camino::Utf8PathBuf` through the parent module imports.

## Integration Points
The tested helper is used by compiletest to build paths such as executable suffixes, actual-output files, and expected-output variants without discarding existing filename extensions.

## Risks
- Only simple relative filenames are tested; directory paths and extension-like path segments are not covered.
- The helper unwraps `file_name`, so callers must not pass root-like paths.

## Test/Build Signals
Passing unit tests signal stable path naming for multi-extension compiletest artifacts such as `.stderr`, `.stdout`, and platform executable suffixes.
