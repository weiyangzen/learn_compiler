# Research: sources/rust/tests/ui/sanitizer/issue-111184-cfi-coroutine-witness.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `issue-111184-cfi-coroutine-witness`. Source comments summarize the scenario as: Regression test for issue 111184, where ty::CoroutineWitness were not expected to occur in encode_ty and caused the compiler to ICE.. In compiletest terms, the expected behavior is encoded by directives and inline annotations.

## Important APIs/Data Structures
- fn `foo`
- fn `bar`
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- Async syntax or future construction is present, so edition parsing and lowered async forms participate in the test.

## Dependencies
- Imports: `std::future::Future`.
- Notable library paths referenced: `std::future`.

## Integration Points
- Edition selection is an integration point because the same syntax/name can change meaning across editions: `edition: 2021`.
- Compiler flags or environment directives are part of the contract: `compile-flags: -Ccodegen-units=1 -Clto -Ctarget-feature=-crt-static -Zsanitizer=cfi -C unsafe-allow-abi-mismatch=sanitizer`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-cfi`, `compile-flags: -Ccodegen-units=1 -Clto -Ctarget-feature=-crt-static -Zsanitizer=cfi -C unsafe-allow-abi-mismatch=sanitizer`, `edition: 2021`, `no-prefer-dynamic`, `only-x86_64-unknown-linux-gnu`, `build-pass`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 0.
- Platform/configuration tokens seen in source: `linux`, `x86_64`.
- Source size: 19 line(s), 524 byte(s), from the listed file only.
