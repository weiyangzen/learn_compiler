# Research: sources/rust/src/tools/miri/src/shims/global_ctor.rs

## Purpose
This file implements execution of global constructors before normal program execution proceeds. It abstracts platform-specific constructor link sections into a small state machine that runs constructor functions when the interpreter stack becomes empty.

## Important APIs/Data Structures
`GlobalCtorState<'tcx>` wraps `GlobalCtorStatePriv`, whose states are `Init`, `Ctors(Vec<(ImmTy, Span)>)`, and `Done`. The key API is `GlobalCtorState::on_stack_empty`, returning `Poll<()>` to indicate whether constructor execution is complete.

## Control Flow
On first entry, `Init` selects a constructor section based on binary format: `.CRT$XCU` for COFF, `__DATA,__mod_init_func` for Mach-O, `.init_array` for ELF and Wasm, and no constructors for unsupported formats. In `Ctors`, the state pops one constructor, resolves the function pointer to an instance, and calls it as `unsafe extern "C" fn()`. It returns `Poll::Pending` after each scheduled call and transitions to `Done` once all constructors are consumed.

## Dependencies
The module depends on rustc target `BinaryFormat`, `ExternAbi::C`, link-section lookup in the interpreter, function-pointer resolution, and thread-root function scheduling.

## Integration Points
The state is driven by the machine scheduler when the stack is empty. Constructors are integrated through the same root-call mechanism used for thread and destructor callbacks, preserving spans for diagnostics.

## Risks
Section matching is intentionally minimal and does not support `.init_array.N` or legacy `.ctors`. Mach-O section type checking is permissive because LLVM currently adds flags implicitly. Constructor order depends on the vector returned by `lookup_link_section` and the use of `pop`.

## Test/Build Signals
Tests should exercise global constructors on ELF, COFF, Mach-O, and Wasm-style link sections, including multiple constructors, unsupported binary formats, bad function pointers, and constructor panics or unwinds.
