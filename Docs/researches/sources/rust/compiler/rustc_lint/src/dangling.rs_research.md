# Research: sources/rust/compiler/rustc_lint/src/dangling.rs

## Purpose

`dangling.rs` implements lints that detect raw pointers produced from temporaries or locals whose storage will not outlive the pointer use. The goal is to catch common dangling-pointer mistakes that type checking alone permits.

## Important APIs/Data Structures

The file declares `DANGLING_POINTERS_FROM_TEMPORARIES` and `DANGLING_POINTERS_FROM_LOCALS`. `DanglingPointers` is the late lint pass. `DanglingPointerLocalContext` carries return-type and body metadata for local-return diagnostics. `DanglingPointerReturnSearcher` finds explicit `return` expressions, while `DanglingPointerSearcher` walks the body and tracks whether traversal is currently inside call arguments.

## Control Flow

`check_fn` first runs `DanglingPointerSearcher` to catch temporary receiver patterns like `temporary.as_ptr()` when the receiver owns an allocation and the method is marked `#[rustc_as_ptr]`. It then checks functions and closures whose declared return type is a raw pointer. For non-1-ZST pointees, it searches explicit returns and the implicit tail expression for address-of-local patterns. `lint_addr_of_local` peels casts, matches `&local`, confirms the local belongs to the same body, and emits the local dangling-pointer lint.

## Dependencies

The pass depends on HIR visitor APIs, `LateContext` type queries, `cx.qpath_res`, layout queries through `cx.typing_env`, `super::utils::peel_casts`, language items such as `String`, `MaybeUninit`, `UnsafeCell`, and diagnostic names such as `Vec`, `Cell`, `CString`, and `SyncUnsafeCell`.

## Integration Points

Diagnostics are emitted using `DanglingPointersFromLocals` and `DanglingPointersFromTemporaries` from `crate::lints`. The temporary lint relies on library methods being annotated with `RustcAsPtr`, so library attribute coverage directly controls what it can detect.

## Risks

The file documents known false negatives: field/index projections from owning temporaries and several reference-to-pointer conversions are not recognized. The call-argument suppression is deliberate because passing a temporary pointer directly into a call may be valid for the call duration; changing that tracking can create noisy false positives.

## Test/Build Signals

Useful tests should cover temporary `as_ptr` receivers, nested block behavior, direct call arguments, explicit and implicit raw-pointer returns, casts around returned local addresses, ZST pointees, and allocation-owning wrapper types.
