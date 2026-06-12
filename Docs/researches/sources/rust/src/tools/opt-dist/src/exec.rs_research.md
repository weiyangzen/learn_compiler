# Research: sources/rust/src/tools/opt-dist/src/exec.rs

## Purpose
This module wraps command execution for opt-dist bootstrap, profile-guided optimization, BOLT flags, metrics, and timer sections.

## Important APIs/data structures
Important APIs/data structures include `CmdBuilder`, `Bootstrap`, `cmd`, `arg`, `env`, `workdir`, `redirect_output`, bootstrap phase methods, `TimerSection`, and metrics recording. File-local definitions include `CmdBuilder`, `arg`, `env`, `workdir`, `redirect_output`, `run`, `cmd`, `Bootstrap`, `build`, `dist`, `llvm_pgo_instrument`, `llvm_pgo_optimize`, `rustc_pgo_instrument`, `without_llvm_lto`, `rustc_pgo_optimize`, `with_llvm_bolt_ldflags`, `with_rustc_bolt_ldflags`, `with_bolt_profile`, and others.

## Control flow
Control flow is tool-oriented: public helpers such as `CmdBuilder`, `arg`, `env`, `workdir`, `redirect_output`, `run`, `cmd`, `Bootstrap`, `build`, `dist`, `llvm_pgo_instrument`, `llvm_pgo_optimize` build paths/options or execute commands, with callers composing them into larger build steps.

## Dependencies
Direct dependencies include `use std::collections::BTreeMap;`, `use std::fs::File;`, `use std::process::{Command, Stdio};`, `use camino::{Utf8Path, Utf8PathBuf};`, `use crate::environment::Environment;`, `use crate::metrics::{load_metrics, record_metrics};`, `use crate::timer::TimerSection;`, `use crate::training::{BoltProfile, LlvmPGOProfile, RustcPGOProfile};`.

## Integration points
Integration point is the optimized distribution build pipeline, especially bootstrap, PGO, BOLT, metrics, and artifact handling.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; command construction and filesystem paths affect real build artifacts, so quoting, working directories, and backups are critical.

## Test/build signals
Build signal is successful compilation of the owning Rust crate/tool and successful execution of its focused unit or integration paths where present.
