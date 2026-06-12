# Research: sources/rust/tests/debuginfo/basic-types-metadata.rs

## Purpose
- Debuginfo test that checks debugger-visible names, values, stepping, type metadata, or cross-crate debug information.
- Source has 85 lines and lives in `sources/rust/tests/debuginfo`.
- Detected 52 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `main`: function declared as `fn main()`.
- `_zzz`: function declared as `fn _zzz()`.
- `_yyy`: function declared as `fn _yyy() -> !`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.
- Panic-capable calls are part of the observable control flow or codegen item set.

## Dependencies
- `//@ compile-flags:-g`
- `//@ ignore-backends: gcc`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Debuginfo tests integrate with debugger command scripts and platform-specific debugger runners.

## Risks
- Debugger tests can vary across GDB, LLDB, CDB, platform ABIs, and debug-info version support.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ compile-flags:-g; //@ ignore-backends: gcc.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ compile-flags:-g; //@ disable-gdb-pretty-printers; //@ ignore-backends: gcc; //@ gdb-command:run; //@ gdb-command:whatis unit.
