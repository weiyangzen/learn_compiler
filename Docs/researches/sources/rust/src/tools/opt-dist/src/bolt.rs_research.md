# Research: sources/rust/src/tools/opt-dist/src/bolt.rs

## Purpose
This module implements BOLT instrumentation and optimization steps for optimized distribution artifacts.

## Important APIs/data structures
Important APIs/data structures include `with_bolt_instrumented`, `bolt_optimize`, `BackedUpFile`, `Environment`, `cmd`, `BoltProfile`, and file-copy backup handling. File-local definitions include `with_bolt_instrumented`, `bolt_optimize`, `BackedUpFile`, `new`, `drop`.

## Control flow
Control flow is tool-oriented: public helpers such as `with_bolt_instrumented`, `bolt_optimize`, `BackedUpFile`, `new`, `drop` build paths/options or execute commands, with callers composing them into larger build steps.

## Dependencies
Direct dependencies include `use anyhow::Context;`, `use camino::{Utf8Path, Utf8PathBuf};`, `use crate::environment::Environment;`, `use crate::exec::cmd;`, `use crate::training::BoltProfile;`, `use crate::utils::io::copy_file;`.

## Integration points
Integration point is the optimized distribution build pipeline, especially bootstrap, PGO, BOLT, metrics, and artifact handling.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; command construction and filesystem paths affect real build artifacts, so quoting, working directories, and backups are critical.

## Test/build signals
Build signal is successful compilation of the owning Rust crate/tool and successful execution of its focused unit or integration paths where present.
