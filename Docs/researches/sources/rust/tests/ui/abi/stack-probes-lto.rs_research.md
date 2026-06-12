# Research: sources/rust/tests/ui/abi/stack-probes-lto.rs

## Purpose
This ABI UI test focuses on `stack probes lto`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[aarch64] only-aarch64" "[x32] only-x86" Compiletest directives include `revisions: aarch64 x32 x64`, `run-pass`, `needs-subprocess`, `ignore-musl FIXME #31506`, `ignore-fuchsia no exception handler registered for segfault`, `compile-flags: -C lto`, `no-prefer-dynamic`.

## Important APIs/Data Structures
- The source is intentionally small; the primary API surface is the test crate plus compiletest annotations embedded in comments.

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.

## Dependencies
- compiletest directive `revisions: aarch64 x32 x64`
- compiletest directive `needs-subprocess`
- compiletest directive `ignore-musl FIXME #31506`
- compiletest directive `ignore-fuchsia no exception handler registered for segfault`
- compiletest directive `compile-flags: -C lto`
- compiletest directive `no-prefer-dynamic`
- compiletest directive `ignore-nto Crash analysis impossible at SIGSEGV in QNX Neutrino`
- compiletest directive `ignore-ios Stack probes are enabled, but the SIGSEGV handler isn't`
- compiletest directive `ignore-tvos Stack probes are enabled, but the SIGSEGV handler isn't`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- The main risk is overfitting to current diagnostic text or lowering behavior rather than the semantic property named by the test.

## Test/Build Signals
- Primary test signals: `revisions: aarch64 x32 x64`; `run-pass`; `needs-subprocess`; `ignore-musl FIXME #31506`; `ignore-fuchsia no exception handler registered for segfault`; `compile-flags: -C lto`; `ignore-nto Crash analysis impossible at SIGSEGV in QNX Neutrino`; `ignore-ios Stack probes are enabled, but the SIGSEGV handler isn't`; `ignore-tvos Stack probes are enabled, but the SIGSEGV handler isn't`; `ignore-watchos Stack probes are enabled, but the SIGSEGV handler isn't`; `ignore-visionos Stack probes are enabled, but the SIGSEGV handler isn't`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 18 line(s), keeping the regression surface compact and reviewable.
