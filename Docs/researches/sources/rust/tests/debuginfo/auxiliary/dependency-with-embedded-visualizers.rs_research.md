# Research: sources/rust/tests/debuginfo/auxiliary/dependency-with-embedded-visualizers.rs

## Purpose
- Debuginfo test that checks debugger-visible names, values, stepping, type metadata, or cross-crate debug information.
- Source has 18 lines and lives in `sources/rust/tests/debuginfo/auxiliary`.
- Detected 3 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `new`: public function declared as `pub fn new(name: String, age: i32) -> Person`.
- `Person`: data type declared as `pub struct Person`.
- Implementation block `impl Person` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- `//@ compile-flags:-g`
- `//@ ignore-lldb`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Debuginfo tests integrate with debugger command scripts and platform-specific debugger runners.

## Risks
- Debugger tests can vary across GDB, LLDB, CDB, platform ABIs, and debug-info version support.

## Test/Build Signals
- Directives: //@ compile-flags:-g; //@ ignore-lldb; //@ no-prefer-dynamic.

## Local Notes
- Representative directives: //@ compile-flags:-g; //@ ignore-lldb; //@ no-prefer-dynamic.
