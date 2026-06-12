# Research: sources/rust/tests/ui/reachable/guard_read_for_never.rs
## Purpose
This file is a reachability and unreachable-code UI test for `guard read for never`. It expected to type-check successfully; contains unsafe/raw-pointer surface; depends on unstable feature gates. The leading source comment notes: `Regression test for <https://github.com/rust-lang/rust/pull/149545#discussion_r2585205872>`.

## Important APIs/Data Structures
- declares `main`

## Control Flow
- The file drives behavior through main function, loops/iteration, raw pointer or unsafe operations.
- Primary callable bodies include: `main`.

## Dependencies
- attribute `#![feature(guard_patterns, never_type)]`
- attribute `#![expect(incomplete_features)]`
- attribute `#![deny(unreachable_code)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.

## Risks
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Reachability warnings depend on diverging-expression analysis and lint placement.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Directive signal: `//@ check-pass`
- Source size: 16 lines; non-comment Rust tokens are present in this listed file only.
