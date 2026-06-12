# Research: sources/rust/tests/ui/sanitizer/new-llvm-pass-manager-thin-lto.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `new-llvm-pass-manager-thin-lto`. Source comments summarize the scenario as: Regression test for sanitizer function instrumentation passes not being run when compiling with new LLVM pass manager and ThinLTO. Note: The issue occurred only on non-zero opt-level.. In compiletest terms, it is expected to fail at runtime.

## Important APIs/Data Structures
- static `mut`
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Notable library paths referenced: `std::ptr`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`, `compile-flags: -Zsanitizer=address -Clto=thin`, `[opt0]compile-flags: -Copt-level=0`, `[opt1]compile-flags: -Copt-level=1`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Stack-depth and overflow behavior depends on target stack probing, sanitizer/runtime options, and optimization level.
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-support`, `needs-sanitizer-address`, `ignore-cross-compile`, `compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`, `no-prefer-dynamic`, `revisions: opt0 opt1`, `compile-flags: -Zsanitizer=address -Clto=thin`, `[opt0]compile-flags: -Copt-level=0`, `[opt1]compile-flags: -Copt-level=1`, `run-fail-or-crash`, `error-pattern: ERROR: AddressSanitizer: stack-use-after-scope`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 0.
- Source size: 30 line(s), 824 byte(s), from the listed file only.
