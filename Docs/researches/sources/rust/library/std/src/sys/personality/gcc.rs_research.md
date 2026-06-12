# Research: sources/rust/library/std/src/sys/personality/gcc.rs

## Purpose

This file implements Rust's personality routine for targets using GCC/libgcc/libunwind-style exception handling, including Itanium ABI, ARM EHABI, and MinGW SEH wrappers.

## Important APIs/Data Structures

Important items are architecture-specific `UNWIND_DATA_REG`, the lang item `rust_eh_personality` variants, `rust_eh_personality_impl`, and `find_eh_action`. It consumes `EHAction` and `EHContext` from the DWARF EH parser.

## Control Flow

The personality routine checks unwind phase flags, asks `find_eh_action` for the current frame, then either continues unwinding, reports a handler, installs a landing-pad context by setting unwind registers and IP, or returns fatal errors. ARM EHABI has a distinct state-machine signature and calls `__gnu_unwind_frame`; MinGW SEH wraps the common implementation through `_GCC_specific_handler`.

## Dependencies

The file depends on the `unwind` crate ABI, target architecture cfgs, DWARF EH parsing, libgcc/libunwind functions, and the Rust `eh_personality` lang item.

## Integration Points

`sys/personality/mod.rs` selects this module for Unix-like GCC-style unwind targets, xous, solid_asp3, PSP, SGX, and Windows GNU/Cygwin paths. Panic unwinding and `extern "C-unwind"` foreign exception handling rely on it.

## Risks

Register numbers must match each architecture's DWARF unwind register mapping. Phase handling must distinguish cleanup, catch, filters, forced unwinds, and terminate actions. Wrong IP adjustment or LSDA interpretation can corrupt unwinding.

## Test/Build Signals

Build signals are cross-target personality compilation. Runtime tests should cover panic unwinding, `catch_unwind`, destructors during unwinding, forced unwind behavior, foreign exception aborts, ARM EHABI backtraces, and MinGW SEH unwinding.
