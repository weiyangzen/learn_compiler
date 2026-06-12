# Research: sources/rust-clippy/tests/ui/infinite_loops.rs

## Purpose
This UI test exercises `clippy::never_loop`, `clippy::while_let_loop`, `clippy::infinite_loop`, `clippy::let_underscore_future` coverage for infinite loops scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::never_loop, clippy::while_let_loop, clippy::infinite_loop, clippy::let_underscore_future, clippy::empty_loop, clippy::if_same_then_else
- Functions: do_something, no_break, all_inf, no_break_return_some_ty, no_break_never_ret, no_break_never_ret_noise, inner_fn, has_direct_break_1, has_direct_break_2, has_indirect_break_1, has_indirect_break_2, break_inner_but_not_outer_1
- Enums: Foo
- Traits: MyTrait
- Impl blocks: MyTrait for String
- Macros: set_or_ret
- API families used: format!/println!/write! family, iterator adapters, numeric casts/arithmetic, synchronization/futures, macros

## Control Flow
- Entry/driver functions include with_loop, foo, main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.
- Async functions create futures whose captures and yield points are analyzed at compile time.

## Dependencies
- Crate attributes: #![allow(clippy::never_loop, clippy::while_let_loop)]; #![warn(clippy::infinite_loop)]; #![allow(clippy::empty_loop)]
- Imports: proc_macros::{external, with_span}; super::do_something
- Compiletest directives: no-rustfix: multiple suggestions add `-> !` to the same fn; aux-build:proc_macros.rs
- Uses explicit `extern crate` declarations for auxiliary or constrained-runtime setup.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::never_loop, clippy::while_let_loop, clippy::infinite_loop, clippy::let_underscore_future, clippy::empty_loop, clippy::if_same_then_else, allowing the harness to run the focused scenario without external setup.
- It also integrates with proc-macro span fixtures referenced directly by the source.
- Module declarations such as issue_12338, issue_14000, tokio_spawn_test, issue15541, issue16155 define local integration boundaries for item ordering and name resolution.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.
- Async desugaring can move captured values across yield points, making Send-ness and lifetime diagnostics sensitive.

## Test/Build Signals
- Source size: 592 lines, 10775 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: no-rustfix: multiple suggestions add `-> !` to the same fn; aux-build:proc_macros.rs.
- Lint levels are declared with crate attributes, including #![allow(clippy::never_loop, clippy::while_let_loop)]; #![warn(clippy::infinite_loop)]; #![allow(clippy::empty_loop)].
- Inline comments mark expected behavior, including: 'inner has statement to break 'outer loop, but it was broken out of early by a labeled child loop; Should not lint (issue #13511); This should lint as we continue the loop itself; This should lint as we continue an inner loop; This should NOT trigger the lint because the async block is spawned, not awaited; This loop should not trigger infinite_loop lint.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
