# Research: sources/rust/src/tools/tidy/src/tests_placement.rs

## Purpose

`tests_placement.rs` enforces the repository migration from the old `src/test` directory to the top-level `tests` directory.

## Important APIs and Data Structures

The public API is `check(root_path, tidy_ctx)`. Constants define `FORBIDDEN_PATH = "src/test"` and `ALLOWED_PATH = "tests"`.

## Control Flow

The check starts a `tests_placement` diagnostic and tests whether `<root>/src/test` exists. If it does, it emits an error instructing the developer to move tests to `<root>/tests`.

## Dependencies

It depends only on `std::path::Path` and tidy diagnostics.

## Integration Points

`main.rs` runs this in the checks-over-tests group with the repository root. It is a coarse repository-layout guard.

## Risks

The check is binary and path-based; any intentionally restored `src/test` directory would fail regardless of contents. It does not validate whether top-level `tests` is otherwise well formed.

## Test and Build Signals

`x test tidy` fails with a move instruction if `src/test` exists.
