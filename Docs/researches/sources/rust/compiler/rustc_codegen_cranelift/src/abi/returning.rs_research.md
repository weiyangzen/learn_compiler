# Research: sources/rust/compiler/rustc_codegen_cranelift/src/abi/returning.rs

## Purpose
This module centralizes return-value ABI handling. It decides where the current function's return value lives, passes hidden return pointers for callees when required, copies call results into destination places, and emits final Cranelift `return_` instructions.

## Important APIs and Data Structures
- `codegen_return_param` creates the `RETURN_PLACE` local, consuming an incoming hidden return pointer for indirect returns.
- `codegen_with_call_return_arg` wraps call emission with optional return-pointer setup and post-call result storage.
- `codegen_return` emits the current function's return instruction according to `fx.fn_abi.ret.mode`.
- The key data structures are rustc `ArgAbi`, `PassMode`, local SSA analysis, `CPlace`, `CValue`, and Cranelift return `Value`s.

## Control Flow
During function prelude, `codegen_return_param` checks the return pass mode. Register-return modes allocate a normal local place, while indirect returns bind `RETURN_PLACE` directly to the incoming pointer block parameter. During call lowering, `codegen_with_call_return_arg` either reuses the destination pointer, creates a temporary stack return area, or expects register results. After the closure emits the call, it writes direct, pair, cast, or temporary indirect results back to `ret_place`.

At MIR return terminators, `codegen_return` reads `RETURN_PLACE` and emits zero, one, two, or cast-fragment return values. Indirect returns emit no Cranelift return values because the caller-supplied memory has already been written.

## Dependencies
This module depends on `rustc_target::callconv::PassMode`, Cranelift values, local `CPlace`/`CValue` operations, and cast helpers from `abi::pass_mode`. It is invoked by `abi/mod.rs` and transitively by `base.rs`.

## Integration Points
`abi/mod.rs` re-exports `codegen_return`, calls `codegen_return_param` in the function prelude, and uses `codegen_with_call_return_arg` for every non-special call. The local map invariant that `RETURN_PLACE` is the first pushed local is established here and consumed throughout `base.rs`.

## Risks
Return handling must mirror signature construction exactly. A mismatch between hidden return pointers and declared returns can break calls or trigger verifier failures. Reusing destination memory for indirect returns is an optimization that assumes the destination is ABI-compatible and writable. Unsized return values are unreachable and unsupported.

## Test/Build Signals
Look at tests involving large aggregate returns, scalar pairs, cast-mode aggregate returns, ignored/ZST returns, and direct returns after call terminators. Cranelift signature verifier failures or incorrect returned values in ABI/FFI tests indicate problems.
