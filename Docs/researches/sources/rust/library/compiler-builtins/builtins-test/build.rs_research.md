# Research: sources/rust/library/compiler-builtins/builtins-test/build.rs

## Purpose

This build script emits target cfg flags for `builtins-test`, especially to mark which f16 and f128 system symbols are unavailable or unreliable on the current target.

## Important APIs/Data Structures

It imports shared `libm/configure.rs` and defines enum `SetCfg` with variants `NoSysF128`, `NoSysF128IntConvert`, `NoSysF16`, `NoSysF16F64Convert`, and `NoSysF16F128Convert`. Each variant has implication rules and a cfg name emitted through `set_cfg`.

## Control Flow

`main` emits rerun metadata, builds a `Config` for `Library::BuiltinsTest`, and calls `configure::emit`. It then inserts cfg flags into a `HashSet` based on target architecture, vendor, OS, env, and target features. Implied flags are added, and all known cfg names are emitted with true/false values.

## Dependencies

The script depends on Cargo build-script environment, the shared libm configure module, and target-specific knowledge encoded in comments and conditionals. It uses `std::collections::HashSet`.

## Integration Points

The emitted cfgs are consumed by float benchmark files and likely tests to avoid linking missing or known-bad system f16/f128 symbols. It centralizes platform exceptions for Windows, Apple, ARM, x86, PowerPC, wasm, LoongArch, and SSE feature availability.

## Risks

Incorrect platform detection can either skip meaningful correctness checks or attempt to link unavailable/ABI-incompatible symbols. The implication graph must remain consistent: disabling broad f16/f128 support should also disable dependent conversion categories.

## Test/Build Signals

Build output cfgs indirectly validate through successful compilation and execution of `builtins-test` tests/benches. Link failures in float benches often point back to missing or incorrect `no_sys_*` cfg decisions here.
