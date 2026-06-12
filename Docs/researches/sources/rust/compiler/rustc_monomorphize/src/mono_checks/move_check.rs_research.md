# Research: sources/rust/compiler/rustc_monomorphize/src/mono_checks/move_check.rs

## Purpose
This file implements monomorphization-time large-move linting. It detects operand moves or argument passing that exceed `move_size_limit` and emits the `LARGE_ASSIGNMENTS` lint, while exempting common allocation constructors whose large input is stored behind a cheap-to-move container.

## Important APIs and Data Structures
`MoveCheckVisitor` is a MIR visitor with `TyCtxt`, current `Instance`, MIR body, and previously reported spans for duplicate suppression. Public entry points are `check_moves` and `skip_move_check_fns`.

Important helper methods include `monomorphize`, `check_operand_move_size`, `check_fn_args_move_size`, `operand_size_if_too_large`, and `lint_large_assignment`. `assoc_fn_of_type` finds inherent associated functions such as `Box::new`.

## Control Flow
`check_moves` walks mono-reachable basic blocks for the instance. `visit_operand` checks normal operands. `visit_terminator` handles `Call` and `TailCall` by checking function arguments separately and deliberately avoids recursively visiting nested operands so argument handling is not duplicated.

For operands, the visitor gets `move_size_limit`, computes the monomorphized operand type, queries layout, and compares byte size to the limit. For call arguments, empty args, disabled limits, non-`FnDef` callees, skipped constructors, and explicit `Operand::Move` arguments are ignored. Lints use the source scope lint root and inlined call-site span when available, and duplicate overlapping spans are suppressed.

`skip_move_check_fns` builds an `FxIndexSet<DefId>` for `Box::new`, `Rc::new`, and `Arc::new` when those types/functions are available.

## Dependencies
The file depends on MIR visitors, mono-reachable traversal, type layout queries, `Instance` monomorphization, HIR `DefId`, lint infrastructure, diagnostic symbols, and `LargeAssignmentsLint` from `errors.rs`.

## Integration Points
`mono_checks/mod.rs` runs `check_moves` for every mono item instance. The provider `skip_move_check_fns` is registered there and queried by this file to avoid linting intentional large moves into heap/shared containers.

## Risks
Layout queries can fail for erroneous types and are ignored. Span deduplication by overlap may suppress nearby legitimate lints, but prevents noisy duplicates from lowered MIR. Foreign-crate inlined code may lack a local lint root, so the lint is skipped. The argument special cases must match actual codegen cost assumptions.

## Test and Build Signals
Tests should cover the `move_size_limit` attribute, direct large operands, function arguments, `Box::new`/`Rc::new`/`Arc::new` exemptions, inlined spans, duplicate suppression, and disabled limit behavior. Successful compiler tests should show lints rather than hard errors.
