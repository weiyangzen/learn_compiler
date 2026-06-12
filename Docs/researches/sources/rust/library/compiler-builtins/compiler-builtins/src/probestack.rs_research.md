# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/probestack.rs

## Purpose
Implements `__rust_probestack` for supported x86/x86_64 non-Windows targets, probing stack pages for large stack allocations.

## Important APIs/Data Structures
The file is gated to `feature = "unmangled-names"`, non-Windows/non-Cygwin, and x86/x86_64. It defines naked `extern "custom"` `__rust_probestack` implementations using inline assembly and target-specific stack/register conventions.

## Control Flow
Function prologues call this helper with the allocation size in a target-specific register. The assembly walks stack pages in page-size increments, touching memory to trigger guard-page growth, then returns without disturbing required caller state. UEFI/x86 has a separate path.

## Dependencies
Depends on naked functions, inline assembly, custom ABI support, target cfgs, and platform stack guard semantics.

## Integration Points
Used by rustc-generated function prologues when stack probing is required. It complements platform `__chkstk`-style helpers but targets Rust's internal symbol.

## Risks
Stack pointer/register preservation is critical. Incorrect probing step size can skip guard pages or corrupt stack frames. Platform cfgs must exclude Windows paths that use different helpers.

## Test/Build Signals
Build should compile only on intended x86/x86_64 targets with `unmangled-names`. Runtime tests need functions with large stack frames to verify guard-page probing and preserved register/stack state.
