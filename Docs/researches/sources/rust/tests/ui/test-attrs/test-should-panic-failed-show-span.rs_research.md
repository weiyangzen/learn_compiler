# Research: sources/rust/tests/ui/test-attrs/test-should-panic-failed-show-span.rs

## Purpose
This source is a UI harness coverage case for test harness attributes, centered on `test-should-panic-failed-show-span` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `fn should_panic_with_any_message`, `fn should_panic_with_message`, `fn should_panic_with_any_message_does_not_panic`, `fn should_panic_with_message_does_not_panic`, `fn should_panic_with_substring_panics_with_incorrect_string`, `fn should_panic_with_substring_panics_with_non_string_value`.
- notable attributes: `#[test]`, `#[should_panic]`.

## Control Flow
- the generated test harness discovers annotated test functions instead of a user `main` annotated tests include `should_panic_with_any_message`, `should_panic_with_message`, `should_panic_with_any_message_does_not_panic`, `should_panic_with_message_does_not_panic`, `should_panic_with_substring_panics_with_incorrect_string`, `should_panic_with_substring_panics_with_non_string_value`.

## Dependencies
- harness directives: `edition:2015..2021`; `compile-flags: --test`; `run-flags: --test-threads=1 --nocapture`; `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`; `normalize-stdout: "TypeId\(0x[0-9a-f]+\)" -> "TypeId($$HEX)"`; `needs-threads`; `needs-unwind (panic)`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- the main risk is accidental broadening or narrowing of the compiler behavior that the small UI case isolates.

## Test/Build Signals
- UI directives/signals: `edition:2015..2021`; `compile-flags: --test`; `run-flags: --test-threads=1 --nocapture`; `run-fail`; `check-run-results`; `exec-env:RUST_BACKTRACE=0`; `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`; `normalize-stdout: "TypeId\(0x[0-9a-f]+\)" -> "TypeId($$HEX)"`; `needs-threads`; `needs-unwind (panic)`; `reference: attributes.testing.should_panic.expected`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 48 line(s); this report was generated from the listed source file only.
