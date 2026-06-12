# Research: sources/rust/tests/ui/debuginfo/debuginfo-inline-callsite-location-macro-2.rs

## Purpose
This `check-pass` test is the uncollapsed companion to the macro callsite debuginfo stress case. It documents the expected behavior when more than 4096 MIR-inlined macro callsites need discriminators and debug info may be dropped after LLVM's 12-bit discriminator space is exceeded.

## Important APIs/Data Structures
The file defines `Something`, `simple_macro!`, `uncollapsed_debuginfo()`, and `main()`. `simple_macro!` expands to `Something::default()` and intentionally has no `collapse_debuginfo` attribute.

## Control Flow
`main()` calls `uncollapsed_debuginfo()`. That function performs 4097 macro invocations, each expanding to a MIR-inlineable default construction.

## Dependencies
The test uses only the standard derive machinery and rustc UI directives. It compiles with debuginfo level 2, no optimization, and MIR inlining forced on.

## Integration Points
It targets rustc's macro span handling, MIR inline callsite metadata, LLVM discriminator encoding, and warning/debug-info dropping behavior. It is excluded from MSVC.

## Risks
The stress effect depends on preserving the 4097 callsites. Accidentally adding `collapse_debuginfo` or changing the macro expansion to a non-inlineable expression would invalidate the coverage.

## Test/Build Signals
The expected result is successful compilation under the specified flags, even though debuginfo for later inline callsites may be omitted internally.
