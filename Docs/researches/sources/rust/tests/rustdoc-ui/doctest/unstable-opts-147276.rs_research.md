# Research: sources/rust/tests/rustdoc-ui/doctest/unstable-opts-147276.rs

## Purpose
This source is a rustdoc doctest extraction and execution test focused on unstable opts 147276. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `doctest`, `rustdoc`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#[used(linker)`.
Representative first code token: `#[used(linker)]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `revisions: normal crate_attr`, `[crate_attr] check-pass`, `[crate_attr] compile-flags: -Zcrate-attr=feature(used_with_arg)`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are doctest extraction, synthesized test crates, and rustdoc test-runner output.

## Risks
Doctest wrapping and temporary working-directory behavior can affect line numbers and output streams. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `revisions: normal crate_attr`, `compile-flags: --test`, `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`, `[crate_attr] check-pass`, `[crate_attr] compile-flags: -Zcrate-attr=feature(used_with_arg)`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#[used(linker)`. The file has 17 lines, giving a compact UI-test surface for golden-output review.
