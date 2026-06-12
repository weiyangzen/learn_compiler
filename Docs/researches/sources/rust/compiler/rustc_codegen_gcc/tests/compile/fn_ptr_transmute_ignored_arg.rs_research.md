# Research: sources/rust/compiler/rustc_codegen_gcc/tests/compile/fn_ptr_transmute_ignored_arg.rs

## Purpose

`fn_ptr_transmute_ignored_arg.rs` is a rustc_codegen_gcc compile-only fixture focused on a regression where transmuting function pointers with an ignored unit argument must still produce a valid callable signature. It is intended to prove the GCC backend accepts or rejects a narrow source construct with the same front-end behavior expected by rustc.

## Important APIs/Data Structures

The test defines `extern "C" fn third(_a: usize, b: usize, c: usize)` and transmutes it to `fn((), usize, usize)`, then calls it with a unit first argument.

## Control Flow

The compiler must lower the transmuted function pointer and call ABI without crashing when one Rust-level argument is represented as an ignored zero-sized value.

## Dependencies

The file depends on the Rust standard/core surface named in the snippet and on the `lang_tester` harness extracting the leading `// Compiler:` metadata. It has no local module dependencies beyond the declarations in the file.

## Integration Points

The fixture is discovered by the GCC backend compile-test runner under `tests/compile`. Its comments provide expected compiler status or stderr snippets, and the source exercises backend lowering without requiring a runtime execution step.

## Risks

Function ABI lowering can desynchronize Rust arguments from backend parameters when an argument is ignored. The regression target is an ICE or wrong argument indexing in GCC call construction.

## Test/Build Signals

A useful signal is that the file is selected by the compile harness and that the emitted status/stderr matches the header. Regressions usually appear as unexpected successful compilation, missing diagnostics, or backend ICEs while lowering the construct.
