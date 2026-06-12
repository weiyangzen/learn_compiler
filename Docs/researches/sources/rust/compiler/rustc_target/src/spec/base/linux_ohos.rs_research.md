# Research: sources/rust/compiler/rustc_target/src/spec/base/linux_ohos.rs

## Purpose
Defines OpenHarmony OS Linux-like target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions` with `env: Ohos`, non-static CRT default, emulated TLS, and disabled native thread-local support over Linux defaults.

## Control Flow
Returns a struct update expression based on `base::linux::opts()`.

## Dependencies
Uses Linux base options, environment enum, TLS model, and target options.

## Integration Points
Concrete OHOS targets inherit Linux behavior with OHOS-specific TLS and CRT defaults.

## Risks
TLS model and CRT static default are runtime/toolchain compatibility choices.

## Test/Build Signals
OHOS link tests, TLS behavior tests, and CRT static option checks are relevant.
