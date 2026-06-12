# Research: sources/rust/tests/rustdoc-ui/doctest/unstable-opts-143930.rs

## Purpose
This source is a rustdoc doctest extraction and execution test focused on unstable opts 143930. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `doctest`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `fn f`.
Attributes shape the test surface: `#[rapx::tag`.
Representative first code token: `#[rapx::tag]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn f`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `compile-flags: --test -Zcrate-attr=feature(register_tool) -Zcrate-attr=register_tool(rapx)`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are doctest extraction, synthesized test crates, and rustdoc test-runner output.

## Risks
Doctest wrapping and temporary working-directory behavior can affect line numbers and output streams. Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `normalize-stdout: "finished in \d+\.\d+s" -> "finished in $$TIME"`, `compile-flags: --test -Zcrate-attr=feature(register_tool) -Zcrate-attr=register_tool(rapx)`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#[rapx::tag`. The file has 14 lines, giving a compact UI-test surface for golden-output review.
