# Research: sources/rust/src/tools/miri/src/shims/extern_static.rs

## Purpose

`shims/extern_static.rs` creates platform-specific extern static allocations that interpreted programs expect to exist, such as Unix `environ`, selected weak dynamic-symbol statics, Windows `_tls_used`, and a shared placeholder for missing weak symbols.

## Important APIs/Data Structures

- `MiriMachine::alloc_extern_static` allocates an `ExternStatic` memory block, writes an immediate value, and registers the pointer by symbol name.
- `MiriMachine::weak_symbol_extern_statics` creates pointer-valued extern statics initialized to dynamic symbols with the same name.
- `MiriMachine::init_extern_statics` performs all target-specific extern static setup.
- State is stored in `MiriMachine::extern_statics` and `missing_weak_symbol`.

## Control Flow

Initialization first registers Unix `environ` when the target is Unix. It then switches on target OS. Linux receives weak statics for `getrandom`, `gettid`, `statx`, and `strlen`; Android receives `signal`, `getrandom`, and `gettid`; Windows receives `_tls_used` as a zero `u8`; Illumos/Solaris receive `pthread_setname_np`. Finally, Miri allocates a `usize` extern-static block containing null and records it as the shared missing weak-symbol placeholder.

`weak_symbol_extern_statics` asserts that each name is a dynamic symbol, creates a const raw pointer to `FnVal::Other(DynSym)`, and allocates/registers it as an extern static.

## Dependencies

The file depends on target OS metadata, environment state for Unix `environ`, dynamic symbol support (`DynSym`), function-pointer creation, interpreter allocation/write APIs, `MiriMemoryKind::ExternStatic`, and helper `write_null`.

## Integration Points

`MiriMachine::late_init` calls `init_extern_statics` after environment initialization. `Machine::extern_static_pointer` in `machine.rs` uses `extern_statics` and `missing_weak_symbol` to resolve foreign static references, while checking declared size/alignment compatibility. Foreign item/dynamic symbol shims use the same `DynSym` names.

## Risks

The set of emulated extern statics is platform-specific and must stay aligned with std/libc expectations. `weak_symbol_extern_statics` asserts that names are known dynamic symbols, so adding a symbol requires dynamic-symbol support elsewhere. Extern static allocation layout must match user declarations or `extern_static_pointer` will reject it. Missing weak symbols share a null allocation because this models symbol linkage rather than real unique static storage.

## Test/Build Signals

Tests should cover Unix `environ`, Linux/Android weak symbols, Windows `_tls_used`, missing weak external statics, declaration size/alignment mismatch diagnostics, and target-specific absence of unsupported extern statics.
