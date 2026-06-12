# Research: sources/llvm-project/mlir/lib/Dialect/Async/IR/Async.cpp

## Purpose

`Async.cpp` implements the MLIR Async dialect operation/type registration and custom behavior for core Async operations. It defines parsing, printing, building, verification, region-branch interfaces, canonicalization, and async-specific function/call/return checks.

## Important APIs/data structures

- `AsyncDialect::initialize()` registers generated Async ops and types.
- `ExecuteOp` implements custom builder, parser, printer, region successor queries, entry successor operands, successor inputs, and type compatibility.
- `CreateGroupOp::canonicalize` removes empty groups that are only awaited.
- `AwaitOp` builds and verifies await behavior for tokens and async values.
- `FuncOp` implements async function build/parse/print/verify.
- `CallOp::verifySymbolUses` validates callee resolution and operand/result type matching.
- `ReturnOp::verify` checks return operands against parent `async.func` result value types.
- `ValueType::print` and `ValueType::parse` implement `!async.value<T>` syntax.

## Control Flow

Dialect initialization expands generated op and type lists. `ExecuteOp::build` appends dependency tokens and body operands, derives `operandSegmentSizes`, creates a token result plus wrapped async value results, creates body block arguments with unwrapped value types, and optionally emits a default `async.yield`. The parser mirrors the custom syntax for dependency lists, async operands with `as` block arguments, optional result types, attributes, and region body. Verification ensures body argument types match unwrapped operand types.

Canonicalization of `async.create_group` scans users and erases the group plus all `await_all` users if no tokens are added. Async function and call verification enforce Async-specific ABI rules: async functions return at least one async token/value, tokens may only be first, calls match symbol function types, and returns provide unwrapped value payloads.

## Dependencies

The file depends on Async IR headers, dialect implementation utilities, function implementation interfaces, LLVM `TypeSwitch`, symbol tables, function interfaces, and generated Async op/type includes.

## Integration Points

This is the core Async dialect implementation consumed by Async transforms, runtime lowering, parser/printer round trips, and MLIR tools that manipulate async operations. The custom operation behavior is also relied on by reference-counting and lowering passes that reason about `async.execute`, `async.await`, `async.func`, and runtime-compatible value types.

## Risks

`ExecuteOp` has delicate type wrapping and region argument rules; mismatches can break region branch analysis or parser/printer round trips. `ReturnOp` assumes returned async function results are `ValueType`s after optional stateful token handling. `CreateGroupOp` canonicalization is only safe when all users are `await_all`; missing a user kind would incorrectly erase observable group behavior.

## Test/build signals

Build signals include generated Async op/type includes and linking of Async dialect interfaces. Test signals include parser/printer round trips for `async.execute`, verifier failures for bad body argument types, await token/value result verification, async function/call/return type mismatch diagnostics, and canonicalization of unused groups awaited only by `async.await_all`.
