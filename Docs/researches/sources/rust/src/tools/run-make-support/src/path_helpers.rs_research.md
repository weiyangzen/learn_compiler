# Research: sources/rust/src/tools/run-make-support/src/path_helpers.rs

## Purpose
This module provides path construction, source/build root access, and shallow/recursive directory search predicates for tests.

## Important APIs/Data Structures
Public APIs include `cwd`, `path`, `source_root`, `build_root`, `shallow_find_files`, `shallow_find_directories`, filename predicate helpers, and `read_dir_entries_recursive`.

## Control Flow
Root helpers read current directory or environment variables. Search helpers iterate direct directory entries, filter files/directories with caller closures, and return matching `PathBuf`s. Predicate helpers inspect file names, prefixes, suffixes, extensions, deny lists, and substrings.

## Dependencies
It depends on `env_var`, `rfs::read_dir`, and std path APIs.

## Integration Points
Compiler wrappers and tests use these helpers for stable paths relative to the test working directory, source checkout, and build root.

## Risks
Filename predicates unwrap UTF-8 conversions and can panic on non-UTF-8 filenames. Shallow helpers do not sort results, so tests requiring deterministic order should sort externally.

## Test/Build Signals
No direct tests. Correctness is reflected by tests finding expected files/directories and by fewer hard-coded path manipulations in test code.
