# Research: sources/nasm/test/riprel2.asm

## Purpose
Focused 64-bit regression for DEFAULT with per-segment abs/rel settings and preprocessor search functions around __?DEFAULT?__. It also verifies stores to symbol operands under es, fs, and gs overrides.

## Important APIs/Data Structures
Uses DEFAULT rel, fs:abs, gs:rel, %note, %find/%findi, MOV stores, segment overrides, and label foo.

## Control Flow
NASM first evaluates %note diagnostics during preprocessing, then encodes dword/qword/implicit-size stores using the active default addressing state.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Diagnostic text from %note and default-state formatting can be brittle; segment-specific default behavior is easy to regress when changing expression classification.

## Test/Build Signals
The metadata assembles at -O0 and -Ox and expects stable stdout/stderr plus riprel2 binary output naming in the test comment.
