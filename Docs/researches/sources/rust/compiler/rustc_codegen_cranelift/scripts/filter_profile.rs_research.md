# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/filter_profile.rs

## Purpose

`filter_profile.rs` is a hybrid bash/Rust utility that runs under cg_clif JIT mode to filter stackcollapse profiles down to cg_clif-relevant samples.

## Important APIs/Data Structures

Important APIs are the bash prelude that sets `RUSTC`, `PROFILE`, and `OUTPUT`, Rust `main() -> Result`, stack string filtering, trim markers for rustc phases and cg_clif codegen, and output writing.

## Control Flow

When executed as a shell script, it re-executes itself with `dist/rustc-clif -Zunstable-options -Cllvm-args=jit-mode -Cprefer-dynamic`. The Rust program reads the input profile, keeps stacks containing `rustc_codegen_cranelift`, drops known uninteresting phases, trims stack starts/ends around key frames, and writes filtered lines with original sample counts.

## Dependencies

Dependencies are bash, a built `dist/rustc-clif`, stackcollapse-format input, Rust std file IO, and stable rustc/cg_clif frame-name strings.

## Integration Points

It integrates with profiling workflows and JIT support from the cg_clif distribution; it does not participate in normal builds or tests.

## Risks

Risks include brittle substring matching as rustc function paths change, panics on malformed profile lines without a count separator, and requiring a prebuilt cg_clif dist for script execution.

## Test/Build Signals

Signals are a filtered output file containing only relevant stack lines, correct usage output when arguments are missing, and successful execution through `rustc-clif` JIT.
