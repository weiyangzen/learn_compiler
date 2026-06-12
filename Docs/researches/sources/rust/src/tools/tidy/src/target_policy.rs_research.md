# Research: sources/rust/src/tools/tidy/src/target_policy.rs

## Purpose

`target_policy.rs` checks target tier policy coverage by ensuring every target specification has a sanity-check assembly LLVM test, except for explicit exceptions.

## Important APIs and Data Structures

The public API is `check(root_path, tidy_ctx)`. Constants define target definition and assembly-test directories, the `//@ revisions: ` prefix, and `EXCEPTIONS`. A `HashSet<String>` tracks target names still missing from assembly tests.

## Control Flow

The check walks `compiler/rustc_target/src/spec/targets/` at depth one and inserts each Rust file stem as a target name. It then walks `tests/assembly-llvm/targets/`, finds lines beginning with `//@ revisions: `, and removes matching target names. Any remaining target not in `EXCEPTIONS` produces an error.

## Dependencies

It depends on `ignore::WalkBuilder`, `crate::walk::{filter_not_rust, walk}`, diagnostics, and target/test directory naming conventions.

## Integration Points

`main.rs` runs this as a compiler-oriented check with the repository root. It links target specification additions to required assembly test coverage.

## Risks

The check only recognizes exact one-target `//@ revisions: <target>` lines. Multi-revision lines or formatting changes may not remove expected targets. The exception list must be pruned as LLVM support and CI behavior change.

## Test and Build Signals

`x test tidy` reports `tests/assembly-llvm/targets/: missing assembly test for <target>` when a target spec lacks policy coverage.
