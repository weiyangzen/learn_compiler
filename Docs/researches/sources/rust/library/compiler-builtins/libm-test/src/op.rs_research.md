# Research: sources/rust/library/compiler-builtins/libm-test/src/op.rs

## Purpose

Defines the typed operation model used by all libm tests. It maps macro-generated function metadata into Rust modules, routine structs, function signatures, argument tuple types, return types, and identifiers.

## Important APIs/Data Structures

`Identifier` enumerates concrete symbol names and exposes `math_op()` lookup into `ALL_OPERATIONS`. `BaseName` represents unsuffixed function families. `MathOp` defines associated C/Rust function types, argument tuples, return types, `IDENTIFIER`, `NAME`, `BASE_NAME`, and callable `ROUTINE`. Type aliases such as `OpRustArgs`, `Arg0`, and `Ret0` make associated types usable in generic code. `create_op_modules` builds `op::<fn_name>::Routine` modules for every function.

## Control Flow

The macro list emits one module per routine. Each module contains a zero-sized `Routine` implementing `MathOp`; the implementation binds the static identifier, signature types, and actual `libm` function path. Test harnesses choose a routine type, then generic bounds provide the correct input generator, call adapter, and output validator.

## Dependencies

The file depends on `api_list_common` operation metadata, `libm_macros` generators, `paste`, and listed test traits `Tuple`, `TupleCall`, and `CheckOutput`. It also links directly to paths emitted by the function-list macro.

## Integration Points

Every generator, basis runner, and precision override flows through `MathOp`. `Identifier` and `BaseName` are also used by `run_cfg.rs`, `precision.rs`, and case list functions to branch on operation family or exact routine.

## Risks

Because most definitions are macro-expanded, metadata drift is a core risk: wrong signatures or paths in the shared operation list propagate into all generated tests. Generic associated type constraints are strict, so new unusual signatures need matching tuple-call, generator, and validator support.

## Test/Build Signals

Compilation is the strongest signal for operation-model correctness. `tests/check_coverage.rs` checks that macro coverage matches the expected function list and catches duplicate identifiers.
