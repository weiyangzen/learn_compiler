# Research: sources/rust/tests/pretty/asm-operand-order.rs

## Purpose
This pretty-printer test exercises `asm operand order` syntax and checks that rustc prints the expanded source in a stable form.
The file has 14 source line(s), with about 9 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`; macros/calls of interest `asm`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates unsafe block or unsafe item, inline assembly so that pretty-printing and parser round-tripping expose the targeted behavior.

## Dependencies
- import statements: `use std::arch::asm`.
- platform/test constraints: `only-x86_64`.

## Integration Points
- Integrated with rustc pretty-print tests; `pretty-mode`/`pp-exact` directives compare normalized printed output.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- inline assembly syntax and operand handling are architecture sensitive.
- pretty-printer normalization can alter whitespace or token ordering without semantic changes.

## Test/Build Signals
- 3 compiletest directive(s), including `pretty-mode:expanded`, `pp-exact:asm-operand-order.pp`, `only-x86_64`.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
