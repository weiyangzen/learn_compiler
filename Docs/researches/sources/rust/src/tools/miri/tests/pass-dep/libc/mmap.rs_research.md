# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/mmap.rs

## Purpose
Validates anonymous memory mapping, byte access, unmapping, invalid flag/length handling, and Linux `mremap` growth semantics.

## Important APIs/Data Structures
- Entry points and helpers: `test_mmap`, `test_mremap`, `main`.
- Local data structures: no substantial custom types; the test primarily uses standard, libc, or crate-provided types.
- Important called APIs: `libc::EINVAL`, `libc::MAP_ANONYMOUS`, `libc::MAP_FAILED`, `libc::MAP_PRIVATE`, `libc::MAP_SHARED`, `libc::MREMAP_MAYMOVE`, `libc::PROT_READ`, `libc::PROT_WRITE`, `libc::c_int`, `libc::c_void`, `libc::mmap`, `libc::mmap64`, `libc::mremap`, `libc::munmap`, `libc::size_t`, `std/core::io::Error`.

## Control Flow
`main` drives the scenario by invoking `test_mmap`, `test_mremap`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@ignore-target: windows # No mmap on Windows`; `//@compile-flags: -Zmiri-disable-isolation -Zmiri-permissive-provenance`.
- Source dependencies include imports `std::io::Error`, `std::{ptr, slice}`; external crates/APIs `libc::EINVAL, libc::MAP_ANONYMOUS, libc::MAP_FAILED, libc::MAP_PRIVATE, libc::MAP_SHARED, libc::MREMAP_MAYMOVE, libc::PROT_READ, libc::PROT_WRITE, libc::c_int, libc::c_void, libc::mmap, libc::mmap64`, `page_size`.

## Integration Points
- This is a Miri pass-dep libc shim test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.

## Risks
- The test relies on permissive provenance and page-size alignment; invalid pointer and huge-length cases are intended to return `EINVAL` instead of causing undefined host behavior.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.
- Platform cfgs and harness target filters are significant; running this outside its intended target can make failures meaningless.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
- Error-signal coverage: expected errno, `ErrorKind`, or Windows last-error values are part of the success criteria, not incidental diagnostics.
