# Research: sources/rust/tests/ui/duplicate/dupe-symbols-3.rs

## Purpose
This UI test checks duplicate-name handling, duplicate symbols, repeated parameters, derive interactions, or overlapping inherent impl detection. The file-specific focus is `dupe-symbols-3.rs` (dupe symbols 3). It carries expected diagnostics such as `ERROR symbol `fail` is already defined`.

## Important APIs/Data Structures
- Functions/methods: `a`, `fail`.
- Attributes/directives in code: `export_name`, `no_mangle`, `#![crate_type]`.
- Expected diagnostics: `ERROR symbol `fail` is already defined`.

## Control Flow
- The flow is organized through helper functions such as `a`, `fail`, with compiletest invoking the crate as directed by the header annotations.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates name resolution, symbol generation, namespace collision checks, derive expansion, and inherent-impl overlap detection.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- namespace or symbol collision tests can be affected by resolver, macro expansion, or mangling changes.

## Test/Build Signals
- Compiletest directives visible in the source: `build-fail`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 14 line(s), so review should focus on the local regression rather than broad project behavior.
