# Research: sources/musl/src/math/x86_64/expl.s

## Purpose
- Implements or defines `expl` for musl's math component.
- Source shape: `.s` file with 101 lines and 1956 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `expl`.
- Assembly operations include: `fldt`, `mov`, `or`, `sub`, `cmp`, `jbe`, `test`, `fld1`, `js`, `fscale`, `fstp`, `ret`, `subq`, `fmul`, `fld`, `fstpt`.

## Control flow
- The assembly exposes labels `expl` and returns through the architecture calling convention.
- The body relies on x87 floating-point stack instructions for long-double or scalar math operations.
- Branches or calls are encoded directly in assembly, so ABI register and stack layout are part of the control-flow contract.

## Dependencies
- No preprocessor includes are present in this file; dependencies are implicit in the assembler ABI or supplied by the including/compilation context.
- Body-level dependencies/calls detected: `exp`, `hi`, `trunc`, `st`, `exp2l`, `fstpt`, `fldl`, `fldt`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- The `x86_64` path is selected only for that target architecture and must remain ABI-compatible with the generic symbol it replaces or supplements.
- Symbol-level integration centers on `expl`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.
- Architecture-specific instruction choices may differ in exception behavior, register clobbers, or long-double format assumptions.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
- Architecture signal: assemble or compile for the named target and inspect that the selected object exports the expected symbol.
