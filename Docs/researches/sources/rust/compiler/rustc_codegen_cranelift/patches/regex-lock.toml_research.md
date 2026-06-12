# Research: sources/rust/compiler/rustc_codegen_cranelift/patches/regex-lock.toml

## Purpose

`regex-lock.toml` is the lockfile injected into the pinned external `rust-lang/regex` checkout used by the extended test suite.

## Important APIs/Data Structures

The important data is Cargo lockfile package metadata for regex, regex-syntax, regex-automata, and their transitive dependencies at the revision declared in `tests.rs`.

## Control Flow

`prepare::GitRepo::fetch` copies this lockfile into the downloaded regex repository, then verifies the repository hash before tests patch and build it.

## Dependencies

Dependencies include the regex repository revision and content hash in `tests.rs`, crates.io package checksums, Cargo lockfile semantics, and local patch/application behavior.

## Integration Points

It integrates with the `test.regex` extended sysroot test, which runs selected regex workspace packages and skips slow or low-value targets.

## Risks

Risks include stale dependency pins, hash mismatches, crate yanks, or dependency updates that change SIMD-heavy coverage. A lockfile mismatch can block preparation before codegen is tested.

## Test/Build Signals

Signals are successful prepare hash verification and successful regex/regex-syntax/regex-automata builds/tests in the extended suite.
