# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/i586/mod.rs

## Purpose

Groups x87-specific routines needed for x86-32 targets without SSE2.

## Important APIs/Data Structures

Submodules `exp_all` and `rounding`; re-exports x87 exponential functions plus `ceil`, `floor`, and `rint`.

## Control Flow

No runtime flow; the module exposes required fallbacks when `x86_no_sse2` is active.

## Dependencies

Depends on sibling i586 assembly files.

## Integration Points

Imported by `arch/mod.rs` even when the optional `arch` feature is disabled because correctness requires these paths.

## Risks

Removing this module or weakening cfgs can reintroduce x87 excess-precision failures on Debian i386-like targets.

## Test/Build Signals

Build signal is successful no-SSE2 x86 compilation and passing math tests that are explicitly adjusted for i586 behavior.
