# Research: sources/rust/compiler/rustc_codegen_cranelift/patches/rand-lock.toml

## Purpose

`rand-lock.toml` is the lockfile injected into the pinned external `rust-random/rand` checkout used by the extended test suite.

## Important APIs/Data Structures

The file contains Cargo lockfile package entries, versions, checksums, and dependency edges for the rand workspace at the revision declared in `tests.rs`.

## Control Flow

`prepare::GitRepo::fetch` copies this file to the downloaded rand repository as `Cargo.lock` when the repository itself does not have one, then verifies the pinned content hash.

## Dependencies

Dependencies are the rand repository revision and content hash in `tests.rs`, Cargo's lockfile format, crates.io package availability or cache, and `prepare.rs` lockfile copy logic.

## Integration Points

It integrates with the `test.rust-random/rand` extended sysroot test, where the patched rand checkout is built and tested with cg_clif.

## Risks

Risks include lockfile drift from the pinned rand revision, checksum changes requiring content-hash updates, and dependency graph changes that affect test coverage or build time.

## Test/Build Signals

Signals are successful `./y.sh prepare` hash verification for rand and successful extended rand workspace build/test under `./y.sh test`.
