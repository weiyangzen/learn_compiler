# Research: sources/rust/compiler/rustc_mir_transform/src/ffi_unwind_calls.rs

## Purpose
`ffi_unwind_calls.rs` provides query logic that detects Rust functions whose bodies can let a foreign unwind enter Rust code, and computes the panic strategy required for linking. It also emits the `FFI_UNWIND_CALLS` lint for inline assembly or FFI/function-pointer calls that may unwind when the containing function itself can unwind.

## Important APIs and Data Structures
- `has_ffi_unwind_calls(tcx, local_def_id) -> bool` is a query provider scanning one MIR body.
- `required_panic_strategy(tcx, LocalCrate) -> Option<PanicStrategy>` determines whether the crate requires unwind, abort, or no fixed final strategy.
- `provide` installs both query providers into `Providers`.
- Diagnostics emitted are `errors::AsmUnwindCall` and `errors::FfiUnwindCall`.
- Key MIR patterns are `TerminatorKind::InlineAsm` with `InlineAsmOptions::MAY_UNWIND` and `TerminatorKind::Call`.

## Control Flow
`has_ffi_unwind_calls` first filters to function-like items, reads built MIR, derives the body ABI from the item type, and exits early if the body itself cannot unwind. It skips cleanup blocks. Inline assembly with `MAY_UNWIND` emits a lint and taints the body. For calls, Rust ABIs are ignored; foreign function definitions are distinguished from function pointers; `layout::fn_can_unwind` decides whether the call can leak a foreign unwind. `required_panic_strategy` returns the local strategy for panic runtimes and abort crates, otherwise scans all HIR body owners and requires `PanicStrategy::Unwind` if any body is tainted.

## Dependencies
The file depends on ABI classification (`ExternAbi`, `layout::fn_can_unwind`), MIR built bodies, HIR body owners, target `PanicStrategy`, inline assembly options, and lint emission through `TyCtxt`. It uses `LOCAL_CRATE` to special-case panic runtimes.

## Integration Points
The query result feeds crate-level panic strategy selection and linting. The comments explicitly coordinate with an `AbortUnwindingCalls` MIR pass: when compiling with `panic=unwind`, that pass will not abort these FFI-unwind sites, so the final linked runtime must also unwind. The lint roots are derived from MIR source scopes.

## Risks
Incorrect ABI classification can either miss unsound foreign unwind leaks or over-restrict linking. The code intentionally ignores Rust ABI calls and non-foreign `FnDef`s even when they use a non-Rust ABI, based on the assumption that Rust-defined calls do not create foreign unwinds at that site. Macro/source-scope handling must keep lint roots valid.

## Test and Build Signals
Relevant signals are UI tests for `ffi_unwind_calls`, inline asm `may_unwind`, foreign function pointers, panic strategy mixing, panic runtime crates, and cleanup-block skipping. Query provider build failures indicate changes in MIR query names, `PanicStrategy`, `ExternAbi`, or `fn_can_unwind` APIs.
