# Research: sources/rust/compiler/rustc_codegen_cranelift/rustfmt.toml

## Purpose

`rustfmt.toml` aligns cg_clif formatting with rustc's style settings.

## Important APIs/Data Structures

Important settings include `version = "Two"`, `use_small_heuristics = "Max"`, `merge_derives = false`, and `imports_granularity = "Module"`.

## Control Flow

Rustfmt reads the file when formatting source files and applies these options to keep formatting stable with rustc conventions.

## Dependencies

Dependencies are the rustfmt component from `rust-toolchain.toml` and rustfmt support for the configured options.

## Integration Points

It integrates with developer formatting workflows and the pinned toolchain component list.

## Risks

Risks are rustfmt option changes across nightlies and formatting churn if settings diverge from rustc or are applied with a different toolchain.

## Test/Build Signals

Signals are `cargo fmt` or `rustfmt` producing stable diffs consistent with rustc style and no option parse errors under the pinned nightly.
