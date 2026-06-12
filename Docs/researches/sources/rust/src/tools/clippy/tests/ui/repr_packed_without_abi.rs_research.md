# Research: sources/rust/src/tools/clippy/tests/ui/repr_packed_without_abi.rs
## Purpose
- This source is a focused Clippy UI coverage for `repr_packed_without_abi`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 5 expects `repr_packed_without_abi` near `struct NetworkPacketHeader {`; line 12 expects `repr_packed_without_abi` near `union Foo {`.

## Important APIs/Data Structures
- Primary lint surface: `repr_packed_without_abi`.
- Defined functions, types, constants, or macros include `NetworkPacketHeader`, `NoLintCNetworkPacketHeader`, `NoLintRustNetworkPacketHeader`.

## Control Flow
- Top-level flow is organized around ``NetworkPacketHeader`, `NoLintCNetworkPacketHeader`, `NoLintRustNetworkPacketHeader`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- No out-of-file dependencies are visible beyond the standard prelude and the Clippy UI harness.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- The fixture is self-contained apart from the standard prelude and Clippy lint driver.

## Risks
- The main risk is over-normalizing the fixture and removing positive or negative examples that pin a specific Clippy diagnostic boundary.
- Expected behavior is tied to ``repr_packed_without_abi``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 2 `//~` expectation marker(s) for `repr_packed_without_abi`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

