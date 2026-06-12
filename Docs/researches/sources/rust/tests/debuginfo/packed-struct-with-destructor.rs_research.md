# Research: sources/rust/tests/debuginfo/packed-struct-with-destructor.rs

## Purpose
This Rust source is a debuginfo test focused on packed struct layout and destructor debug behavior. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `Packed`, `PackedInPacked`, `PackedInUnpacked`, `Unpacked`, `UnpackedInPacked`, `PackedInPackedWithDrop`, `PackedInUnpackedWithDrop`, `UnpackedInPackedWithDrop`, `DeeplyNested`
- Functions and entry points: `drop`, `main`, `zzz`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `packed`, `packedInPacked`, `packedInUnpacked`, `unpackedInPacked`, `packedInPackedWithDrop`, `packedInUnpackedWithDrop`, `unpackedInPackedWithDrop`, `deeplyNested`
- Feature/representation attributes: `repr(packed)`

## Control Flow
Execution initializes deterministic locals, reaches a `zzz`/breakpoint marker, and then debugger commands evaluate variables or step through statements. The tiny program shape isolates debuginfo behavior from unrelated runtime logic.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, LLDB command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (1 markers), and debugger check lines. Active debugger surfaces: GDB (9 commands), LLDB (9 commands).

## Risks
The main risks are layout and indirection assumptions. Pointer/reference rendering, packed-field access, ownership lowering, and target pointer width can change debugger output even when source semantics are unchanged.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 242 lines; directive summary includes 9 GDB, 9 LLDB, and 0 CDB commands. Relevant gates/exclusions: compile-flags:-g, ignore-backends:gcc.
