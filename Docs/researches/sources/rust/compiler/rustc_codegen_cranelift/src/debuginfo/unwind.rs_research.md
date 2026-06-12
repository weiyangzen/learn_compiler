# Research: sources/rust/compiler/rustc_codegen_cranelift/src/debuginfo/unwind.rs

## Purpose
This module generates unwind information, primarily `.eh_frame` for System V targets and optional LSDA `.gcc_except_table` data for Rust unwinding. It also supports registering JIT unwind tables on non-Windows platforms.

## Important APIs and Data Structures
- `EXCEPTION_HANDLER_CLEANUP` and `EXCEPTION_HANDLER_CATCH` define Cranelift exception tag numbers shared with call lowering.
- `UnwindContext` owns endian state, a gimli `FrameTable`, and an optional CIE ID.
- `UnwindContext::new` creates a System V CIE, sets address/personality/LSDA encodings, and defines `DW.ref.rust_eh_personality` when unwinding is enabled.
- `add_function` converts Cranelift unwind info into FDEs and optional LSDA data.
- `emit` writes `.eh_frame` into an `ObjectProduct`.
- `register_jit` writes and registers JIT EH frames with `__register_frame`.

## Control Flow
Initialization gets target endian and asks Cranelift's ISA for a System V CIE. PIC settings determine pointer encodings. When unwinding is enabled, the code imports `rust_eh_personality`, creates a local data reference for it, and stores the personality address in the CIE. For each compiled function, `add_function` skips unsupported macOS x86_64 object behavior, obtains Cranelift unwind info, converts System V info to an FDE, builds an LSDA table from compiled call sites and exception-handler tags, defines LSDA data, and attaches it to the FDE. Emission serializes EH-frame bytes and applies relocations through `object.rs`.

## Dependencies
The module depends on Cranelift unwind metadata, gimli frame/section writers, Cranelift module/object APIs, local `emit::WriterRelocate`, `gcc_except_table`, and `WriteDebugInfo`.

## Integration Points
`abi::codegen_call_with_unwind_action` uses the same exception handler tag constants when creating `try_call` exception tables. The backend object/JIT finalization path should create an `UnwindContext`, call `add_function` for compiled functions, and then emit or register it.

## Risks
Unwind data is target- and object-format-sensitive. macOS x86_64 is skipped due to object crate limitations. Personality and LSDA are currently added broadly when unwinding is enabled rather than only when necessary. Unsupported unwind variants are unimplemented. JIT registration intentionally leaks frame data because unregistering is not supported.

## Test/Build Signals
Panic/unwind tests, cleanup drop tests, catch handlers, object inspection of `.eh_frame`/`.gcc_except_table`, and JIT panic propagation are important. Runtime unwind crashes or missing personality/LSDA relocations are key regressions.
