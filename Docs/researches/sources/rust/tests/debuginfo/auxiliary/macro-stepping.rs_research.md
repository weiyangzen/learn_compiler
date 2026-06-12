# Research: sources/rust/tests/debuginfo/auxiliary/macro-stepping.rs

## Purpose
- Debuginfo test that checks debugger-visible names, values, stepping, type metadata, or cross-crate debug information.
- Source has 10 lines and lives in `sources/rust/tests/debuginfo/auxiliary`.
- Detected 1 compiletest directive lines.
- Extracted 1 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `new_scope`: local macro used to shape repeated test code or spans.

## Control Flow
- The file relies on type checking, item collection, or compiletest metadata rather than a runtime entry point.

## Dependencies
- `//@ compile-flags:-g`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Debuginfo tests integrate with debugger command scripts and platform-specific debugger runners.

## Risks
- Debugger tests can vary across GDB, LLDB, CDB, platform ABIs, and debug-info version support.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ compile-flags:-g.

## Local Notes
- Representative directives: //@ compile-flags:-g.
