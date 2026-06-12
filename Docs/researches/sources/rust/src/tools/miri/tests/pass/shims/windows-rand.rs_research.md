# Research: sources/rust/src/tools/miri/tests/pass/shims/windows-rand.rs

## Purpose
Exercises a Miri host/platform shim used by interpreted standard-library calls. The source is 58 line(s) long and contains 4 assertion site(s), 4 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. type aliases: `NTSTATUS`, `BOOLEAN`, `BOOL`. statics/constants: `BCRYPT_USE_SYSTEM_PREFERRED_RNG`, `BCRYPT_RNG_ALG_HANDLE`. The notable runtime/API surface is raw pointer helpers; Windows-specific APIs. Important call sites or helper names include `link`, `BCryptGenRandom`, `RtlGenRandom`, `ProcessPrng`, `not`, `size_of_val`, `try_into`, `unwrap`, `null_mut`, `as_mut_ptr`, `len`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 4 assertion site(s) encode the expected result; 4 unsafe marker(s) isolate operations that Miri must validate. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `core::ffi::c_void`, `core::mem::size_of_val`, `core::ptr::null_mut`. attributes: `link(name = "bcrypt")`, `link(name = "advapi32")`, `link_name = "SystemFunction036"`, `cfg(target_arch = "x86")`, `link(name = "bcryptprimitives", kind = "raw-dylib", import_name_type = "undecorated")`, `cfg(not(target_arch = "x86"))`, `link(name = "bcryptprimitives", kind = "raw-dylib")`. test directives: `only-target: windows # this directly tests windows-only functions`. runtime/library surface: core library; conditional compilation. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
