# Research: sources/llvm-project/mlir/include/mlir/IR/PDLPatternMatch.h.inc

## Purpose

`PDLPatternMatch.h.inc` optionally exposes PDL-backed pattern matching support to `PatternMatch.h`. When `MLIR_ENABLE_PDL_IN_PATTERNMATCH` is enabled, it defines runtime value wrappers, result packaging, native constraint/rewrite function adapters, PDL pattern configuration, and `PDLPatternModule`. When disabled, it provides minimal stubs that preserve selected API shapes.

## Important APIs/Data Structures

- `PDLValue` is an opaque tagged value for PDL bytecode interpreter values. Kinds include attribute, operation, type, type range, value, and value range.
- `PDLResultList` stores results produced by native PDL rewrites and owns temporary storage for ranges whose lifetime must be extended.
- `PDLPatternConfig` and `PDLPatternConfigBase<T>` define optional per-pattern configuration with begin/end rewrite hooks and `TypeID`-based casting.
- `PDLPatternConfigSet` stores unique configuration objects and dispatches rewrite notifications.
- `PDLConstraintFunction` and `PDLRewriteFunction` are low-level native function signatures over `PatternRewriter`, `PDLResultList`, and `ArrayRef<PDLValue>`.
- `detail::pdl_function_builder::ProcessPDLValue<T>` and its helper bases adapt PDL values to high-level C++ argument/result types.
- `buildConstraintFn` and `buildRewriteFn` wrap user-friendly C++ functions into low-level PDL functions.
- `PDLPatternModule` owns a `ModuleOp` containing `pdl.pattern` operations plus registered native constraint/rewrite functions and pattern configs.

## Control Flow

With PDL enabled, PDL bytecode invokes registered native constraints and rewrites through `PDLConstraintFunction`/`PDLRewriteFunction`. If a user registers an already-compatible function, it is stored directly. Otherwise, the function builder inspects function traits, verifies or asserts the `PDLValue` argument kinds, converts them to requested C++ types, invokes the user function, and packages return values into `PDLResultList`.

`PDLResultList` handles scalar values directly and stores range values indirectly. For temporary `TypeRange` and `ValueRange` results, it materializes backing vectors to keep range storage alive for bytecode consumption.

`PDLPatternModule` owns the PDL module, merges other modules, registers named native functions, attaches config sets to patterns, and exposes move-out accessors for functions/config maps when compiling or applying patterns.

With PDL disabled, the file provides stub classes. Attempts to use `PDLPatternModule::getContext()` are unreachable, and registration methods mostly no-op.

## Dependencies

The file depends on `mlir/Config/mlir-config.h` for `MLIR_ENABLE_PDL_IN_PATTERNMATCH`. The enabled path includes builders, builtin ops, and LLVM `TypeSwitch`. It also relies on declarations from `PatternMatch.h`, `OwningOpRef`, `ModuleOp`, `PatternRewriter`, `TypeID`, attributes, types, values, ranges, and LLVM function traits.

## Integration Points

- `PatternMatch.h` includes this file before defining `RewritePatternSet`.
- `RewritePatternSet` stores a `PDLPatternModule`, merges PDL patterns, and exposes them to pattern drivers.
- Native PDL constraints and rewrites integrate through `PDLPatternModule::registerConstraintFunction` and `registerRewriteFunction`.
- Pattern configs can coordinate rewrite setup/teardown through `notifyRewriteBegin` and `notifyRewriteEnd`.
- The build configuration decides whether real PDL pattern support or stubs are available.

## Risks

- The enabled/disabled split means code that compiles against the stubs can still fail at runtime if it calls unsupported functionality.
- `PDLValue` stores opaque pointers and relies on the `Kind` tag plus assertions; wrong kind handling can become unsafe in non-debug builds.
- The function adapter assumes the first argument of high-level native functions is `PatternRewriter &` and indexes subsequent arguments from PDL values.
- `std::string` arguments are intentionally rejected for argument processing because they require copies; callers should use `StringRef`.
- PDL does not currently preserve constraint application ordering, so `verifyAsArgs` remains as a compatibility path.

## Test/Build Signals

This file is a conditional include guarded by `MLIR_IR_PDLPATTERNMATCH_H` and `MLIR_ENABLE_PDL_IN_PATTERNMATCH`. Build coverage should include configurations with PDL pattern matching both enabled and disabled. Tests should exercise native PDL constraints, native rewrites returning scalars/ranges/tuples/failure, config attachment, module merging, and stub behavior in disabled builds.
