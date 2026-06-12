# Research: sources/rust/compiler/rustc_monomorphize/src/mono_checks/abi_check.rs

## Purpose
This file performs monomorphization-time ABI checks for each function instance and its call sites. It rejects unsupported unsized parameters for non-rustic ABIs and detects functions or calls whose ABI requires target features not enabled for the callee or caller.

## Important APIs and Data Structures
`UsesVectorRegisters` classifies ABI argument passing as fixed vector, scalable vector, or none. `passes_vectors_by_value` inspects `PassMode` and `BackendRepr`.

Main check functions are `do_check_simd_vector_abi`, `do_check_unsized_params`, `check_instance_abi`, `check_call_site_abi`, `check_callees_abi`, and public `check_feature_dependent_abi`.

## Control Flow
`check_feature_dependent_abi` checks the instance definition and then all mono-reachable call terminators. Definition checks compute `fn_abi_of_instance`, skip `ExternAbi::Unadjusted`, and report unsized-parameter or vector-feature errors at the definition span.

Call-site checks skip rustic and unadjusted ABIs for performance and special handling. They compute ABI from function pointers or resolved `FnDef` instances, skip compiler intrinsics, and report errors at the call span/lint root. SIMD checks inspect each argument and return ABI; fixed vector requirements come from target vector ABI feature tables, scalable requirements from scalable-vector target metadata, and x86 `vectorcall` additionally requires `sse2`.

## Dependencies
The file depends on `rustc_abi` pass modes, backend representations, canonical ABI data, target callconv `FnAbi`, MIR traversal, `Instance`, `TyCtxt`, HIR ids, spans, and diagnostic structs from `errors.rs`.

## Integration Points
`mono_checks/mod.rs` invokes `check_feature_dependent_abi` from the `check_mono_item` query. It runs after an instance's MIR is available and before codegen relies on ABI compatibility. Diagnostics point either to the function definition or to individual call sites.

## Risks
ABI computation failures are deferred because codegen will report them, but missed checks could allow soundness problems on targets where vector registers require explicit features. Overchecking rustic ABI call sites would be expensive, so the file carefully distinguishes definition and call checks. Tail calls and `#[track_caller]` interactions are partly handled elsewhere in collection.

## Test and Build Signals
Tests should cover fixed and scalable vector ABIs, x86 `vectorcall`, disabled target features, non-rustic unsized parameters, function pointers, direct function calls, and intrinsic skips. UI diagnostics should distinguish call-site wording from definition-site wording.
