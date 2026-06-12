# Research: sources/rust/src/tools/clippy/tests/ui/manual_swap_auto_fix.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `manual_swap` lint through focused positive and negative UI cases for manual swap behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_swap_auto_fix.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 95 lines and 9 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_swap`.
- Crate attributes/directives: `warn(clippy::manual_swap); no_main`.
- Local definitions: fn `swap1`, fn `swap2`, fn `swap3`, fn `swap4`, fn `swap5`, fn `swap6`, fn `swap7`, fn `swap8`, fn `issue_14931`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `swap1`, fn `swap2`, fn `swap3`, fn `swap4`, fn `swap5`, fn `swap6`, fn `swap7`, fn `swap8`, fn `issue_14931`.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `9` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_swap`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_swap_auto_fix.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `manual_swap` diagnostics at 9 annotated location(s).
