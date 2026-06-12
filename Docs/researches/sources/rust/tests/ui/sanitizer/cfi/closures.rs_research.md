# Research: sources/rust/tests/ui/sanitizer/cfi/closures.rs
## Purpose
This listed file exercises sanitizer CFI/KCFI compile-time option and type-metadata behavior for `closures`. Source comments summarize the scenario as: Check various forms of dynamic closure calls. In compiletest terms, it is expected to compile and run successfully.

## Important APIs/Data Structures
- fn `foo`
- fn `dyn_fn_with_params`
- fn `call_fn_trait`
- fn `fn_ptr_cast`
- fn `use_fnmut`
- fn `fn_to_fnmut`
- fn `hrtb_helper`
- fn `hrtb_fn`
- fn `fnonce`
- fn `use_closure`
- fn `closure_addr_taken`
- fn `use_closure_once`
- fn `closure_once_addr_taken`
- Attributes present: `#![feature(fn_traits)]`, `#![feature(unboxed_closures)]`, `#[test]`.

## Control Flow
- The test emits text through standard I/O macros or `Write`, making output ordering and pipe behavior relevant.
- Extern declarations or FFI attributes are parsed/type-checked as part of the compile-time path.

## Dependencies
- Notable library paths referenced: `std::mem`.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -C target-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`, `[cfi] compile-flags: -C codegen-units=1 -C lto -C prefer-dynamic=off -C opt-level=0`, `[cfi] compile-flags: -Z sanitizer=cfi`, `[kcfi] compile-flags: -Z sanitizer=kcfi`, `[kcfi] compile-flags: -C panic=abort -Z panic-abort-tests -C prefer-dynamic=off`, `compile-flags: --test`.
- Revision-specific annotations mean the test is run in multiple compiletest configurations with different expected diagnostics.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `revisions: cfi kcfi`, `only-linux`, `ignore-backends: gcc`, `[cfi] needs-sanitizer-cfi`, `[kcfi] needs-sanitizer-kcfi`, `compile-flags: -C target-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`, `[cfi] compile-flags: -C codegen-units=1 -C lto -C prefer-dynamic=off -C opt-level=0`, `[cfi] compile-flags: -Z sanitizer=cfi`, `[kcfi] compile-flags: -Z sanitizer=kcfi`, `[kcfi] compile-flags: -C panic=abort -Z panic-abort-tests -C prefer-dynamic=off`, `compile-flags: --test`, `run-pass`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(fn_traits)]`, `#![feature(unboxed_closures)]`, `#[test]`.
- Platform/configuration tokens seen in source: `linux`.
- Source size: 91 line(s), 1885 byte(s), from the listed file only.
