# Research: sources/rust/compiler/rustc_codegen_cranelift/src/abi/mod.rs

## Purpose
This module is the main ABI and calling-convention bridge between rustc MIR semantics and Cranelift IR. It converts rustc `FnAbi`/`ArgAbi` descriptions into Cranelift `Signature`s, imports callable functions into the module, initializes the function prelude and local map, lowers MIR call and drop terminators, and emits calls with the correct unwind behavior.

## Important APIs and Data Structures
- `clif_sig_from_fn_abi` builds a Cranelift `Signature` from a rustc `FnAbi`, combining an optional indirect return pointer with flattened argument ABI parameters.
- `conv_to_call_conv` maps Rust canonical ABIs to Cranelift `CallConv`, rejecting unsupported ABIs such as interrupt, Arm, and Swift with fatal diagnostics.
- `get_function_sig` and `import_function` are the public entry points for monomorphized function declarations.
- `FunctionCx::get_function_ref`, `lib_call`, and `lib_call_unadjusted` provide direct function references and compiler/runtime libcall emission.
- `codegen_fn_prelude` fills `fx.local_map`, lowers incoming parameters to `CValue`s/`CPlace`s, handles spread `rust-call` arguments, `#[track_caller]`, SSA locals, and unsized argument borrowing.
- `CallArgument` records a lowered argument value plus whether it is owned by a MIR move, which matters for indirect ABI passing.
- `CallTarget` abstracts direct and indirect Cranelift calls.
- `codegen_call_with_unwind_action` emits either normal calls or `try_call`/exception-table based calls.

## Control Flow
Function setup starts by appending Cranelift block params for function params, running local SSA analysis, creating the return place through `returning`, lowering every MIR argument according to `ArgAbi`, installing caller-location state, allocating remaining locals, and jumping to the MIR start block. Call lowering first resolves special cases: compiler-builtins recursion restrictions, `llvm.*` shims, Rust intrinsics, and no-op drop glue. It then computes the callee ABI, marks cold blocks, unpacks `RustCall` tuple arguments, appends track-caller metadata, selects direct/virtual/indirect call mechanics, adjusts each argument for its pass mode, optionally patches C variadic signatures, and delegates return handling to `returning::codegen_with_call_return_arg`.

Drop lowering resolves drop glue for the place type. Empty glue jumps directly, dynamic drops load the drop function from the vtable and branch around null drops, and ordinary drops call resolved glue with a pointer argument plus optional caller location. Unwind-aware calls either emit plain `call`/`call_indirect`, or build Cranelift exception tables with cleanup tags and branch to cleanup/terminate blocks.

## Dependencies
The module depends on rustc ABI/layout machinery (`FnAbi`, `PassMode`, `CanonAbi`, `ExternAbi`), Cranelift IR/module APIs (`Signature`, `AbiParam`, `FuncRef`, `SigRef`, `ExceptionTableData`), and local helpers from `pass_mode`, `returning`, `base`, `debuginfo`, `intrinsics`, `vtable`, and `value_and_place`.

## Integration Points
`base.rs` calls `codegen_fn_prelude`, `codegen_terminator_call`, `codegen_drop`, and `codegen_return` during MIR traversal. Constant emission and panic code use `import_function` and `FunctionCx::lib_call`. The unwind tags exported from debuginfo must match the tags used here in `try_call` exception tables. `pass_mode.rs` and `returning.rs` own the detailed argument/return conversions this module orchestrates.

## Risks
ABI mismatches are high risk because signature construction, call argument lowering, and return lowering must agree exactly with rustc and Cranelift target conventions. Varargs support is intentionally narrow and rejects non-integer params; Apple AArch64 padding is a target-specific hazard. Windows and s390x `i128` libcall return handling is special-cased. Unsupported ABIs and variadic function definitions fatal out. Ownership-sensitive indirect argument passing can introduce hidden copies or aliasing bugs if MIR move/copy classification is wrong.

## Test/Build Signals
Useful signals are Cranelift verifier success, rustc ABI/codegen tests for extern ABIs, dynamic trait object calls, `#[track_caller]`, variadic C calls, panics/unwinding, and targets with special handling such as Windows, s390x, Apple AArch64, x86_64 SysV/Win64. Failures often appear as incompatible declaration errors, verifier errors, linker/runtime ABI corruption, or wrong unwinding behavior.
