# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/rpath/tests.rs

## Purpose
`rpath/tests.rs` verifies the core rpath helper behavior in `rpath.rs`: stable duplicate removal and relative rpath construction for common and edge-case paths.

## Important APIs/Data Structures
- `minimize_rpaths()` is tested for first-occurrence duplicate removal.
- `RPathConfig` supplies target flavor, output filename, and linker kind to relative path tests.
- `get_rpath_relative_to_output()` is tested directly with library paths.

## Control Flow
`test_minimize1()` and `test_minimize2()` pass repeated `OsString` values and assert that duplicates are removed without sorting. `test_rpath_relative()` creates a config for `bin/rustc` and `lib/libstd.so`, then expects `@loader_path/../lib` on macOS and `$ORIGIN/../lib` elsewhere. `test_rpath_relative_issue_119571()` checks that an output filename without a parent directory and a library filename without a parent directory do not panic.

## Dependencies
- Imports `rpath.rs` internals through `use super::*`.
- Uses `PathBuf`, `Path`, and platform `cfg!(target_os = "macos")`.
- Tests rely on the current working directory being canonicalizable because `get_rpath_relative_to_output()` canonicalizes `.` and parent directories.

## Integration Points
- Protects rpath argument generation used by the final linker command.
- The issue regression test guards a user-facing path shape where `rustc` output or library input may be a bare filename.
- Complements linker argument tests, which verify later conversion of `-rpath` pairs for C compiler drivers.

## Risks
- The tests exercise direct helper output, not full linker invocation or runtime dynamic loading.
- Expected relative paths depend on canonicalization behavior and the test process's filesystem environment.
- Non-macOS Unix targets share the `$ORIGIN` assertion; target-specific loader quirks beyond Darwin are not covered here.

## Test/Build Signals
- Passing duplicate tests signals stable rpath minimization.
- Passing relative path tests signals correct platform prefix selection and parentless path handling.
- A full compiler test should additionally run a linked binary with rpath-dependent shared libraries.
