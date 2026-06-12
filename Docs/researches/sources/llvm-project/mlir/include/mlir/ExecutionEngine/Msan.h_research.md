# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/Msan.h

## Purpose

`Msan.h` provides a small compatibility macro for marking memory initialized when MemorySanitizer cannot instrument JIT-compiled code.

## Important APIs and Data Structures

The header defines `MLIR_MEMORY_SANITIZER` when Clang's `memory_sanitizer` feature is active and then defines `MLIR_MSAN_MEMORY_IS_INITIALIZED(p, s)` either as `__msan_unpoison((p), (s))` or as an empty macro.

## Control Flow

Runtime or execution-engine code calls the macro before accessing memory produced by JITed code. Under MSan it unpoisons the memory range; otherwise it compiles away.

## Dependencies

It depends on `__has_feature` detection and, when enabled, `<sanitizer/msan_interface.h>`.

## Integration Points

This header is used by execution-engine runtime code and tests that exchange buffers with JITed code under MemorySanitizer.

## Risks

Incorrect range sizes can hide real uninitialized-memory bugs or leave false positives. The macro is intentionally no-op outside MSan builds, so callers must not depend on side effects other than unpoisoning.

## Test/Build Signals

Signals include successful compilation with and without MSan, absence of false MSan reports for initialized JIT outputs, and sanitizer tests that still catch genuinely uninitialized host memory.
