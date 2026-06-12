# Research: sources/rust/tests/debuginfo/auxiliary/cross_crate_spans.rs

## Purpose
- Debuginfo test that checks debugger-visible names, values, stepping, type metadata, or cross-crate debug information.
- Source has 17 lines and lives in `sources/rust/tests/debuginfo/auxiliary`.
- Detected 2 compiletest directive lines.
- Extracted 2 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `generic_function`: public function declared as `pub fn generic_function<T: Clone>(val: T) -> (T, T)`.
- `zzz`: function declared as `fn zzz()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- `//@ compile-flags:-g`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Debuginfo tests integrate with debugger command scripts and platform-specific debugger runners.

## Risks
- Debugger tests can vary across GDB, LLDB, CDB, platform ABIs, and debug-info version support.

## Test/Build Signals
- Directives: //@ no-prefer-dynamic; //@ compile-flags:-g.

## Local Notes
- Representative directives: //@ no-prefer-dynamic; //@ compile-flags:-g.
