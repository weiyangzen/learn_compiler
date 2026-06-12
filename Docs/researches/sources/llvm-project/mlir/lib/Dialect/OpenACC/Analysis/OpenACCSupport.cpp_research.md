# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Analysis/OpenACCSupport.cpp

## Purpose
This file implements the `OpenACCSupport` analysis wrapper. It delegates OpenACC support queries to an optional implementation object when present and otherwise falls back to default utility functions.

## Important APIs/data structures
- `OpenACCSupport::getVariableName(Value)` returns a variable display/name string.
- `OpenACCSupport::getRecipeName(RecipeKind, Type, Value)` returns a privatization recipe name.
- `OpenACCSupport::emitNYI(Location, const Twine &)` emits a not-yet-implemented diagnostic.
- `OpenACCSupport::emitRemark(Operation *, function, StringRef)` emits categorized remarks.
- `OpenACCSupport::isValidSymbolUse` and `isValidValueUse` validate OpenACC symbol/value use.
- `OpenACCSupport::getOrCreateGPUModule` retrieves or creates an OpenACC GPU module.

## Control Flow
Every method first checks whether `impl` is set. If so, it calls the implementation-specific method. Otherwise it calls default functions from `OpenACCUtils` or `OpenACCUtilsGPU`. `getRecipeName` has one additional fallback behavior: if the type-only recipe name is empty, it emits an NYI diagnostic at the variable location or an unknown location for the type context.

## Dependencies
The file depends on `OpenACCSupport.h`, `OpenACCUtils.h`, and `OpenACCUtilsGPU.h`. Through those interfaces it relies on MLIR values, types, locations, operations, regions, symbol references, GPU module operations, diagnostics, and remarks.

## Integration Points
This wrapper is an extension point for frontends or toolchains that need customized naming, diagnostics, remark emission, validity rules, or GPU-module management. Without a custom implementation, it integrates directly with default OpenACC utility behavior.

## Risks
Fallback recipe naming assumes only type matters and treats missing recipes as incomplete privatization support. Location selection in that path depends on whether a variable value is available. Custom implementations must preserve expected semantics for symbol/value validity or they can change verifier/pass behavior globally for OpenACC consumers.

## Test/build signals
Tests should cover both default fallback behavior and custom-implementation delegation. Important cases include empty recipe-name diagnostics, symbol/value validation passthrough, remark category propagation, and `getOrCreateGPUModule` with create enabled and disabled.
