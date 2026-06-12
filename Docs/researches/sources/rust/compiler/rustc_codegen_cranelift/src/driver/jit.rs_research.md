# Research: sources/rust/compiler/rustc_codegen_cranelift/src/driver/jit.rs

## Purpose

This file implements JIT execution mode for executable crates. It builds a Cranelift `JITModule`, codegens all mono items into it, finalizes definitions, looks up the generated `main`, and invokes it with command-line arguments.

## Important APIs/Data Structures

- `create_jit_module(tcx, crate_info)`: constructs the ISA, `JITBuilder`, symbol lookup, `UnwindModule<JITModule>`, debug context, and allocator definitions.
- `run_jit(tcx, target_cpu, jit_args) -> !`: top-level JIT pipeline that validates crate type, compiles mono items, finalizes definitions, calls `main`, and exits with its return code.
- `codegen_and_compile_fn`: lowers and compiles one function into the JIT module.
- `dep_symbol_lookup_fn`: loads dynamic library dependencies and returns a symbol lookup closure for JIT imports.

## Control Flow

`run_jit` rejects non-executable crate types, builds `CrateInfo`, creates the JIT module, collects all CGU mono items into a deduplicated map, predefines functions, and then codegens functions and statics. `MonoItem::GlobalAsm` is rejected with a span fatal. After mono items, it creates the entry wrapper, aborts on accumulated errors, finalizes definitions, constructs C-compatible `argv`, declares/imports `main`, transmutes the finalized function pointer, calls it, and exits.

`codegen_and_compile_fn` rejects naked functions, installs the Cranelift timing profiler, reuses a cached Cranelift `Function`, calls `codegen_fn`, then `compile_fn`. It passes an empty `global_asm` buffer and fatals if inline assembly produced assembly text, because inline asm is not supported in JIT mode.

`dep_symbol_lookup_fn` inspects dependency linkage for executable output. Static dependencies emit diagnostics because JIT mode can only load dylibs. Dynamic libraries are loaded with `libloading`, leaked for process lifetime, and searched by symbol name.

## Dependencies

The file depends on `cranelift_jit`, rustc `CrateInfo`, mono item collection, codegen function attributes, the local `allocator`, `base`, `compiler_builtins`, `debuginfo`, `main_shim`, `pretty_clif`, and `unwind_module` modules, plus `libloading` for dynamic dependency lookup.

## Integration Points

JIT mode integrates with rustc crate type checking, dependency metadata, compiler-builtins registration, allocator shim generation, the common mono item predefinition helper in `driver/mod.rs`, regular function/static codegen, and the backend's entry wrapper creation. It intentionally does not integrate with object-file output or global assembly compilation.

## Risks

- The final `main` pointer is transmuted to an `extern "C"` function pointer; the generated signature must match the wrapper.
- Static dependencies cannot be loaded, so dependency format diagnostics are important before symbol lookup is used.
- Dynamic libraries are loaded with `unwrap`, so invalid dylib paths panic after dependency selection.
- Global asm, inline asm, and naked asm are rejected in JIT mode; crates requiring them cannot run.
- All mono items are collected into a `FxHashMap`, so duplicate mono items are collapsed before codegen.

## Test/Build Signals

Useful signals include JIT-running an executable crate, rejecting a library crate, rejecting global asm or naked asm with clear diagnostics, dependency cases with dynamic and static crates, and programs that use allocator shims. Runtime failures may appear as missing symbols from the JIT lookup closure or process exit codes returned by generated `main`.
