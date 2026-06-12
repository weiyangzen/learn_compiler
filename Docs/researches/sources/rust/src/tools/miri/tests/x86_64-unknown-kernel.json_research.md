# Research: sources/rust/src/tools/miri/tests/x86_64-unknown-kernel.json

## Purpose
This target specification describes a bare x86_64 unknown-kernel target for Miri tests.

## Important APIs/data structures
Important fields include LLVM target, architecture, pointer width, data layout, panic/OS settings, and feature-related target metadata. Notable declarative keys/sections include `{`, `"llvm-target": "x86_64-unknown-none",`, `"target-endian": "little",`, `"target-pointer-width": 64,`, `"target-c-int-width": 32,`, `"data-layout": "e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128",`, `"arch": "x86_64",`, `"os": "none",`.

## Control flow
Control flow is declarative: the owning tool reads the configuration and applies the fields during test selection, target loading, or crate compilation.

## Dependencies
Dependencies are schema-level: rustc target specification loading and Miri/rustc target-feature interpretation.

## Integration points
Integration point is rustc/Miri target loading for custom target tests.

## Risks
Key risks: target-specific flags and cfgs must remain aligned with the intended architecture; schema drift or typo-level edits can break automation before runtime tests begin.

## Test/build signals
Build signal is target-spec JSON parsing by rustc/Miri; field names and target semantics must remain valid.
