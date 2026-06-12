# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/eval/shim.rs

## Purpose

`shim.rs` implements special-call handling for the MIR interpreter. It evaluates intrinsics, selected lang items, allocator hooks, selected `extern "C"` functions, atomics, special `Clone` cases, and redirections whose Rust MIR bodies are absent, unsuitable for const eval, or intentionally replaced by interpreter behavior.

## Important APIs and Data Structures

- `EvalLangItem` enumerates lang items with direct interpreter behavior: `BeginPanic`, `SliceLen`, and `DropInPlace`.
- `Evaluator::detect_and_exec_special_function` is the entry point from `eval.rs` call dispatch. It detects intrinsics, C externs, allocator attributes, lang items, special tuple/fn-pointer/closure `Clone`, and caches non-special functions.
- `Evaluator::detect_and_redirect_special_function` redirects `PanicFmt` to `ConstPanicFmt`.
- `exec_intrinsic` handles the main intrinsic table, including size/align queries, type names, drop checks, pointer comparisons and metadata, integer arithmetic, overflow helpers, copies, pointer offsets, transmutes, bit operations, rotates, discriminants, `const_eval_select`, volatile-ish loads, writes, raw pointer aggregation, and float math intrinsics.
- `exec_atomic_intrinsic` implements atomic operations as ordinary single-threaded loads/stores/read-modify-write operations.
- `exec_extern_c` provides interpreter implementations for C symbols such as `memcmp`, `write`, pthread TLS functions, `syscall`, `sched_getaffinity`, and `getenv`.
- `exec_lang_item`, `exec_alloc_fn`, `exec_clone`, and `exec_clone_for_fields` implement targeted runtime semantics outside normal MIR.
- `size_align_of_unsized` computes runtime size/align for str, slice, dyn, and tail-unsized structs using pointer metadata.

## Control Flow

Function-call execution enters `detect_and_exec_special_function`. Intrinsics are dispatched by name, with `atomic_` names delegated to `exec_atomic_intrinsic` and `simd_` names delegated to `eval/shim/simd.rs`. Extern C functions are detected by container ABI and dispatched by symbol name. Allocator attributes are handled before lang items. Lang items return raw result bytes that the caller writes into the destination interval. Non-special functions are cached in `not_special_fn_cache` to avoid repeated detection.

`exec_intrinsic` is a large name match. It first handles atomic, SIMD, and float-suffixed intrinsics, then processes Rust core intrinsics by validating argument counts and generic args, reading bytes from `IntervalAndTy`, computing result bytes, and writing them to the destination. Intrinsics that are declarations requiring override but are not implemented return `NotSupported`; non-override unknown intrinsics return `false` so normal MIR execution can proceed.

`exec_extern_c` reads raw pointer arguments, manipulates interpreter memory, and writes return codes or pointers. TLS is modeled with `TlsData`; random data for `SYS_getrandom` uses the evaluator's deterministic RNG; `write` appends to interpreter stdout/stderr.

`exec_atomic_intrinsic` treats fences as no-ops, loads/stores as normal memory accesses, exchange/fetch ops as read-modify-write byte operations, and compare-exchange as construction of a `(T, bool)` tuple using layout-aware aggregation.

## Dependencies

This shim depends on private interpreter types from `eval.rs`: `Evaluator`, `Address`, `Interval`, `IntervalAndTy`, `IntervalOrOwned`, `Locals`, `MirEvalError`, `Layout`, `Ty`, `TyKind`, `GenericArgs`, `from_bytes!`, `not_supported!`, and `pad16`. It also uses rust-analyzer signature and attribute queries, lang items, module lookup, drop-glue analysis, target ABI metadata, and next-solver regions. SIMD-specific behavior is in the local `simd` submodule.

## Integration Points

The primary integration point is `Evaluator::exec_fn_with_args` in `eval.rs`, which calls `detect_and_exec_special_function` before normal MIR lookup. `detect_and_redirect_special_function` participates in the same call path after direct special execution fails. Allocator shims integrate with the evaluator heap. Extern C shims integrate with captured `MirOutput`, crate environment variables, TLS state, and syscall emulation. The intrinsic table shares layout, memory, vtable, type-display, and function-trait execution machinery from the core evaluator.

## Risks

The shim deliberately approximates runtime behavior. Atomics ignore concurrency and memory ordering. Some arithmetic paths have FIXME comments for signedness or precise rounding. Pointer comparison, offset, metadata, and volatile operations are byte-level approximations. Extern C support is symbol-name based and intentionally tiny; unsupported file descriptors, syscalls, and C functions stop evaluation. Allocator deallocation is a no-op, and reallocation only copies in the growth case. Environment lookup and deterministic random bytes are interpreter-specific. The `not_special_fn_cache` must avoid caching functions whose special status depends on generics or late lang-item behavior.

## Test and Build Signals

Build signals include successful compilation when intrinsic names, lang item ids, allocator attributes, and ABI metadata change upstream. Test signals should cover panic payload extraction, slice length, drop-in-place, tuple/fn-pointer/closure clone, allocator allocation/reallocation, common math intrinsics, size/align/type-name/needs-drop intrinsics, overflow and rotate operations, copy/write/read intrinsics, discriminant evaluation, `const_eval_select`, atomics, stdout/stderr writes, pthread TLS, `getenv`, `SYS_getrandom`, and unsupported paths that should produce stable `NotSupported` or UB errors.
