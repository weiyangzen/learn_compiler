# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/x86/mod.rs

## Purpose

Groups x86 SSE2-era math support for square root and FMA.

## Important APIs/Data Structures

Submodules `detect`, `fma`, and `sqrt`; re-exports `fma`, `fmaf`, `sqrt`, and `sqrtf`.

## Control Flow

No runtime algorithm; runtime dispatch lives in `fma`, while this module exposes the selected architecture namespace.

## Dependencies

Depends on sibling x86 files and parent cfg requiring SSE2-capable x86/x86_64 path.

## Integration Points

Imported by `arch/mod.rs` when `target_feature = "sse2"`.

## Risks

If this module is exposed without SSE2, sqrt assembly is invalid; if hidden, public wrappers fall back to slower generic paths.

## Test/Build Signals

x86/x86_64 builds and FMA feature tests are the relevant signals.
