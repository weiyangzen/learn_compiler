# Research: sources/rust/src/tools/compiletest/src/read2/tests.rs

## Purpose
This file unit-tests `read2.rs` output abbreviation logic without spawning child processes. It focuses on `ProcOutput`, the private accumulator that determines when captured stdout/stderr should remain full or become truncated.

## Important APIs/Data Structures
- `ProcOutput::new`, `extend`, and `into_bytes` are exercised directly because the tests live in the same module tree.
- `MAX_OUT_LEN` and `FILTERED_PATHS_PLACEHOLDER_LEN` define expected boundaries for truncation and filtered-length accounting.
- Test vectors are byte arrays rather than UTF-8 strings, matching the accumulator's raw byte responsibilities.

## Control Flow
Each test creates a `ProcOutput`, feeds one or more byte slices through `extend`, then checks the resulting bytes or internal `Full` state. The long-output tests construct exact truncation banners and compare both length and contents to avoid dumping hundreds of KiB on failure.

## Dependencies
The tests depend only on `std::io::Write` and private items from `crate::read2`. They do not require platform-specific pipe implementations, making them stable across Unix, Windows, and fallback builds.

## Integration Points
These tests validate the behavior relied on by `TestCx::read2_abbreviated` and `run_make` when large compiler outputs or long local paths are captured. They are especially important for UI tests, where output comparison is only meaningful if truncation behavior is deterministic.

## Risks
- The tests do not exercise real pipe interleaving, EOF behavior, or platform-specific unsafe code.
- They validate filtered-length math for simple paths, but not realistic build-root path sets or escaped Windows variants.
- A test name contains a typo, which is harmless but can make search results less polished.

## Test/Build Signals
`cargo test -p compiletest read2` or the compiletest crate's unit-test target should run these cases. Passing tests signal that abbreviation banners, skipped-byte counts, and filtered-path placeholder accounting still match callers' expectations.
