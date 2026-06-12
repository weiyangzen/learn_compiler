# Research: sources/rust/src/tools/miri/tests/pass/shims/env/current_exe.rs

## Purpose
Exercises Miri process-environment shims, including argument, directory, executable, home, temp, and variable behavior depending on the file. The source is 8 line(s) long and contains 0 assertion site(s), 0 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. The notable runtime/API surface is environment operations. Important call sites or helper names include `current_exe`, `unwrap`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. successful completion is driven by straight-line evaluation and normal process exit. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::env`. no crate-level feature gate is visible in the file. test directives: `only-on-host: the Linux std implementation opens /proc/self/exe, which doesn't work cross-target`, `compile-flags: -Zmiri-disable-isolation`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
host-facing shims are sensitive to isolation flags, forwarded environment, paths, and platform differences. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
the program compiles and exits successfully under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
