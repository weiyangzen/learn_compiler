# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/IR/AsyncOps.td

## Purpose
Defines Async dialect operations for asynchronous execution, async functions/calls, waits, groups, coroutine lowering scaffolding, and runtime reference-counted values.

## Important APIs/Data Structures
Key ops include `async.execute`, `async.func`, `async.call`, `async.return`, `async.yield`, `async.await`, `async.create_group`, `async.add_to_group`, `async.await_all`, coroutine ops, and runtime ops such as `runtime.create`, `runtime.await`, `runtime.store`, `runtime.load`, `runtime.add_ref`, and `runtime.drop_ref`.

## Control Flow
High-level async IR uses `execute`, async functions, calls, awaits, and groups. Lowering passes convert this into coroutine and runtime operations, then later conversions lower runtime interactions further.

## Dependencies
The file includes async dialect/types plus control-flow, infer-type, side-effect, call, symbol, function, and assembly interfaces.

## Integration Points
Generated op classes are included by `Async.h` and consumed by async lowering, runtime conversion, canonicalization, bytecode, and parser/printer tests.

## Risks
Async token/value/group ownership and side effects must match runtime reference counting. Region, terminator, and call-interface constraints are semantic boundaries; relaxing them can make later lowering invalid.

## Test/Build Signals
Signals include generated `AsyncOps.h.inc` and `.cpp.inc`, dialect documentation, verifier tests for each op, and conversion tests from high-level async constructs to runtime/coroutine ops.
