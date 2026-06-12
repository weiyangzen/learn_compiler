# Research: sources/rust/tests/mir-opt/tls_access.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around tls access for `tls access` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 15 source line(s), with about 9 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `thread_local`.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR tls_access.main.runtime-optimized.after.mir`.

## Dependencies
- feature gates: `thread_local`.
- compile flags: `compile-flags: -Zmir-opt-level=0`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 2 compiletest directive(s), including `skip-filecheck`, `compile-flags: -Zmir-opt-level=0`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
