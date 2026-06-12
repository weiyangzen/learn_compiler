# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/block.rs

## Purpose

`block.rs` lowers MIR basic-block terminators into backend control flow, calls, returns, exception-handling pads, inline assembly, and call ABI argument/return plumbing. It is the main terminator codegen layer for `FunctionCx`, sitting between MIR control-flow semantics and the `BuilderMethods` backend abstraction.

## Important APIs and data structures

- `TerminatorCodegenHelper` carries the current MIR block and terminator and centralizes funclet-aware target lookup, branching, calls, and inline assembly.
- `MergingSucc` records whether a single-successor MIR block was merged into the current backend block instead of emitted as a separate branch target.
- `CallKind` distinguishes normal calls from guaranteed tail calls.
- `ReturnDest` describes where a call result lands: ignored, directly stored to a `PlaceRef`, or captured into an operand local.
- `FunctionCx` methods cover all major terminators: `codegen_switchint_terminator`, `codegen_return_terminator`, `codegen_drop_terminator`, `codegen_assert_terminator`, `codegen_call_terminator`, `codegen_asm_terminator`, `codegen_resume_terminator`, and `codegen_terminate_terminator`.
- `load_cast` and exported `store_cast` implement ABI cast-target load/store handling for aggregate return and argument representations.

## Control flow

`codegen_block` obtains the backend block with `try_llbb`, emits statements, emits trailing statement debuginfo, and dispatches the terminator through `codegen_terminator`. If `codegen_terminator` returns `MergingSucc::True`, the sole successor is marked `CachedLlbb::Skip` and the loop continues with that successor in the same backend block.

`codegen_terminator` sets the debug location and matches each MIR terminator. Gotos use `funclet_br`; switches use constant-folding, conditional branches, optimized bool-like cases, or weighted switches; returns load from the MIR return place according to return ABI; drops call resolved drop glue unless it is a no-op; asserts branch to a generated panic block only when the condition is not compile-time successful; calls and tail calls flow into `codegen_call_terminator`; inline asm operands are converted before `do_inlineasm`.

`codegen_call_terminator` resolves callable operands as `FnDef` or `FnPtr`, handles no-op drop glue, intrinsic special cases, LLVM intrinsic calls, virtual dispatch through vtables, `extern "rust-call"` tuple spreading, `#[track_caller]` caller location arguments, tail-call indirect-argument temporaries, and final call emission via `TerminatorCodegenHelper::do_call`.

Exception flow is handled through `llbb_with_cleanup`, `landing_pad_for`, `terminate_block`, and funclet-aware cleanup returns. Older landing-pad paths store exception/personality pairs in `personality_slot`; newer EH instruction paths create funclets and catch/cleanup pads.

## Dependencies

The file depends heavily on `rustc_middle::mir` terminator types, `rustc_middle::ty::Instance`, `FnAbi`/`ArgAbi`/`PassMode`, `rustc_abi` layout primitives, and target/codegen attributes. Internal dependencies include `operand::OperandRef`, `OperandValue`, `place::PlaceRef`, `LocalRef`, `CachedLlbb`, `common` langcall helpers, `meth` vtable helpers, `MemFlags`, and the backend traits in `crate::traits`.

## Integration points

- Called from `mod.rs` through `FunctionCx::codegen_block` during `codegen_mir`.
- Receives locals initialized by `arg_local_refs` and `initialize_locals`.
- Calls `codegen_statement`, `codegen_operand`, `codegen_place`, `codegen_intrinsic_call`, `debug_introduce_local`, and `get_caller_location`.
- Publishes `store_cast` through `mir::mod.rs`.
- Delegates all IR operations to `BuilderMethods`, so backend-specific lowering is isolated behind trait methods.

## Risks

- ABI mode handling is dense: mistakes around `PassMode::Indirect`, `PassMode::Cast`, scalar pairs, or tail-call stack-frame reuse can produce wrong calling conventions.
- EH paths are target-sensitive, especially MSVC funclets and wasm nested cleanup termination.
- Basic-block merging relies on RPO and predecessor invariants; invalid cache state can skip required blocks.
- Intrinsic and LLVM-intrinsic special cases bypass parts of normal call handling and must keep return storage/debug updates consistent.
- Packed or underaligned destinations are intentionally rejected in some call-result paths.

## Test/build signals

Useful signals include compiler codegen tests for calls, tail calls, unwinding, `#[track_caller]`, inline asm, virtual calls, asserts, and ABI casts. Backend builds should exercise LLVM IR verification, MIR codegen tests, panic/unwind tests on MSVC and wasm EH targets, and compiletest suites covering `rust-call`, C variadic functions, and scalar-pair returns.
