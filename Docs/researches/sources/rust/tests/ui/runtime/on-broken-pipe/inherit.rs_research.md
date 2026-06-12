# Research: sources/rust/tests/ui/runtime/on-broken-pipe/inherit.rs
## Purpose
This listed file exercises Rust runtime SIGPIPE and broken-pipe process behavior for `inherit`. Source comments summarize the scenario as: By default the Rust runtime resets SIGPIPE to SIG_DFL before exec'ing child processes so opt-out of that with `-Zon-broken-pipe=kill`. See https://github.com/rust-lang/rust/blob/bf4de3a874753bbee3323081c8b0c133444fed2d/library/std/src/sys/pal/unix/process/process_unix.rs#L359-L384. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- fn `main`
- fn `assert_inherit_sigpipe_disposition`
- Attributes present: `#![feature(rustc_private)]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- It spawns subprocesses with `std::process::Command`, so parent/child status, stdout/stderr, and inherited process state are observable behavior.

## Dependencies
- Extern crates: `libc`.
- Notable library paths referenced: `std::process`, `libc`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Zon-broken-pipe=kill`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Signal handling and libc interactions are platform-sensitive; host defaults can affect observed process disposition or cleanup.
- Subprocess and stdio assertions can be sensitive to buffering, inherited handles, and platform-specific exit status encoding.

## Test/Build Signals
- Compiletest directives observed: `ignore-cross-compile because aux-bin does not yet support it`, `ignore-remote because aux-bin does not yet support it`, `only-unix because SIGPIPE is a unix thing`, `aux-bin: assert-inherit-sig_dfl.rs`, `aux-bin: assert-inherit-sig_ign.rs`, `run-pass`, `compile-flags: -Zon-broken-pipe=kill`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(rustc_private)]`.
- Platform/configuration tokens seen in source: `unix`.
- Source size: 31 line(s), 1250 byte(s), from the listed file only.
