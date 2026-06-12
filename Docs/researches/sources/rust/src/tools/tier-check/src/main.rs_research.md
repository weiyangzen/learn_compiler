# Research: sources/rust/src/tools/tier-check/src/main.rs

Purpose

This Rust command-line tool validates the platform support page in the rustc book against the compiler's actual target list. It receives the markdown source path and a `rustc` executable path, extracts target triples documented in table rows, compares them with `rustc --print=target-list`, and reports missing, stale, or invalidly named targets.

Important APIs/Data Structures

- `std::env::args().skip(1)` supplies the documentation source path and rustc path.
- `std::process::Command::new(rustc).arg("--print=target-list")` is the authoritative target source.
- `HashSet<&str>` stores both compiler targets and parsed documentation targets, enabling set-difference checks.
- `ignore_target_names` is a fixed allowlist for existing Tier 3 target triples containing dots.

Control Flow

`main` parses arguments, runs rustc, exits successfully if rustc cannot run, parses stdout into `target_list`, reads the markdown source, extracts backtick-delimited target names from table-like lines, and computes `missing` and `extra` differences. It then checks every compiler target name for characters outside ASCII alphanumeric, dash, and underscore unless allowlisted, prints all diagnostics, and exits with status 1 if any validation failed.

Dependencies

The tool uses only the Rust standard library. Its runtime dependency is a working `rustc` binary capable of printing the target list and a platform support markdown file formatted with target triples in backtick code spans.

Integration Points

It integrates with rustc book validation, likely through bootstrap/tidy checks that keep platform support documentation synchronized with compiler target registration. The diagnostic text tells contributors to update the source file when a target is added or removed.

Risks

The markdown parser is intentionally simple: it assumes relevant rows start with `` ` `` or `[` and contain `|`, and that the first backtick span is the target triple. Documentation format changes can create false positives or panics. The tool exits 0 when rustc itself fails, which avoids cascading failures but can hide target-list validation if rustc invocation is unexpectedly broken.

Test/Build Signals

Build signal is a normal Rust binary build. Runtime success requires no missing documented targets, no extra documented targets, and no invalid target names except the explicit dotted-target allowlist.
