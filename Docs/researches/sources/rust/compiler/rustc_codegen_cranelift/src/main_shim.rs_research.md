# Research: sources/rust/compiler/rustc_codegen_cranelift/src/main_shim.rs

## Purpose
This file creates the C ABI entry wrapper that calls Rust `main`, either through the `start` lang item or directly in JIT mode.

## Important APIs/Data Structures
`maybe_create_entry_wrapper` is the public entry. It uses `TyCtxt::entry_fn`, `Instance`, Cranelift `Signature`, `FunctionBuilder`, `Module::declare_function`, `declare_func_in_func`, and local ABI helpers such as `get_function_sig`, `import_function`, and `conv_to_call_conv`.

## Control Flow
The wrapper is skipped if there is no entry function, if a local main was not generated into the module, or if a nonlocal main is handled by a non-primary codegen unit. `create_entry_fn` builds a Cranelift function with `argc`, `argv`, and `sigpipe`, imports Rust main, then either calls main and `Termination::report` directly for JIT or calls the `start` lang item for normal compilation.

## Dependencies
It depends on rustc lang items `Start` and `Termination`, target `entry_name` and `entry_abi`, Cranelift frontend building APIs, and local ABI/function import code.

## Integration Points
This module links generated Cranelift code to the platform entry symbol expected by the linker. It also integrates JIT execution with Rust main return normalization.

## Risks
The JIT path explicitly ignores `#[lang = "start"]` and has FIXME comments around program arguments and ABI handling for `Termination::report`. Entry symbol duplicate declarations are fatal. Non-pointer-sized return normalization only handles 32-bit and 64-bit pointer types.

## Test/Build Signals
Executable smoke tests and JIT main tests are primary signals. Failures appear as missing entry symbols, duplicate entry definitions, invalid main return ABI, or incorrect process exit status.
