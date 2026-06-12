# Research: sources/musl/src/math/x86_64/exp2l.s

## Purpose
- Implements or defines `expm1l, `exp2l` for musl's math component.
- Source shape: `.s` file with 83 lines and 1355 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `expm1l`, `exp2l`.
- Assembly operations include: `fldt`, `fldl2e`, `fmulp`, `movl`, `flds`, `fucomip`, `fld1`, `jb`, `fstp`, `fchs`, `ret`, `fabs`, `ja`, `f2xm1`, `call`, `pop`.

## Control flow
- The assembly exposes labels `expm1l`, `exp2l` and returns through the architecture calling convention.
- The body relies on x87 floating-point stack instructions for long-double or scalar math operations.
- Branches or calls are encoded directly in assembly, so ABI register and stack layout are part of the control-flow contract.

## Dependencies
- No preprocessor includes are present in this file; dependencies are implicit in the assembler ABI or supplied by the including/compilation context.
- Body-level dependencies/calls detected: `st`, `fstpt`, `fsts`, `flds`, `fstps`, `rint`, `fldt`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- The `x86_64` path is selected only for that target architecture and must remain ABI-compatible with the generic symbol it replaces or supplements.
- Symbol-level integration centers on `expm1l`, `exp2l`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.
- Architecture-specific instruction choices may differ in exception behavior, register clobbers, or long-double format assumptions.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
- Architecture signal: assemble or compile for the named target and inspect that the selected object exports the expected symbol.
