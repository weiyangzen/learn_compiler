# Research: sources/rust/compiler/rustc_target/src/spec/base/wasm.rs

## Purpose
Defines generic WebAssembly target options.

## Important APIs/Data Structures
Exposes `options() -> TargetOptions`. Important fields include Wasm binary format, Wasm family, only-cdylib dynamic linking, `.wasm` suffixes, max 64-bit atomics, abort panics, single-thread mode, `rust-lld` Wasm linker, self-contained linking, static relocation, local-exec TLS, disabled GDB scripts/arange section, standard EH LLVM arg, and no `argc/argv` main requirement.

## Control Flow
A macro generates direct and cc-prefixed Wasm LLD arguments for stack size, stack-first layout, and no demangling. The function builds pre-link args and returns a full `TargetOptions` literal.

## Dependencies
Uses binary format, linker flavor, panic strategy, relocation/TLS models, link self-contained defaults, `add_link_args`, and `cvs!`.

## Integration Points
Concrete Wasm targets build from these defaults, adding OS/env-specific behavior such as WASI or Emscripten as needed.

## Risks
Single-thread default, static relocation, and panic-abort are intentionally conservative and may evolve with Wasm threads/PIC/exceptions. Linker stack layout flags affect memory safety diagnostics.

## Test/Build Signals
Wasm compile/link tests, LLD flag compatibility, atomics/thread feature tests, panic/unwind configuration tests, and `.wasm` artifact checks are relevant.
