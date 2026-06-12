# Research: sources/rust/compiler/rustc_target/src/spec/base/linux_wasm.rs

## Purpose
Defines a hybrid Linux/Wasm target base with musl environment and WebAssembly linker/runtime assumptions.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. Important fields include Wasm and Unix families, Linux OS, musl env, only-cdylib dynamic linking, `.wasm` suffixes, abort panics, `rust-lld` Wasm linker, self-contained WASI CRT objects, static relocation, local-exec TLS, atomics/bulk-memory/mutable-globals/sign-ext features, and `entry_name: __main_void`.

## Control Flow
A local macro builds linker arguments for cc and non-cc Wasm LLD forms. `opts` constructs pre-link args and returns a full `TargetOptions` literal.

## Dependencies
Uses linker flavor, link self-contained defaults, CRT object helpers, OS/env, panic/relocation/TLS enums, `add_link_args`, and `cvs!`.

## Integration Points
Concrete Linux-on-Wasm targets use this base to combine WASI-style startup objects with Linux-facing target identity.

## Risks
`--allow-undefined`, stack layout, static relocation, and self-contained CRT assumptions are major linker/runtime decisions. The feature set assumes Wasm threads support.

## Test/Build Signals
Wasm link tests, stack overflow/layout checks, self-contained CRT tests, thread/atomic feature checks, and cdylib-only behavior tests are relevant.
