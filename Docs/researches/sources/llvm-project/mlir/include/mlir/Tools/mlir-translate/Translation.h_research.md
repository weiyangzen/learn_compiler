# Research: sources/llvm-project/mlir/include/mlir/Tools/mlir-translate/Translation.h

## Purpose

`Translation.h` declares the translation registry for converting to and from MLIR and for file-to-file translations involving MLIR.

## Important APIs and Data Structures

- Function aliases cover source-manager-to-MLIR, raw-source-manager-to-MLIR, string-to-MLIR, MLIR-to-output, full file translation, and dialect registration callbacks.
- `Translation` stores a `TranslateFunction`, description, and optional input alignment, and invokes the function with source manager, output stream, and context.
- `TranslateToMLIRRegistration`, `TranslateFromMLIRRegistration`, and `TranslateRegistration` register named translations.
- The templated `TranslateFromMLIRRegistration` overload type-checks the root operation and emits an error on mismatch.
- `TranslationParser` exposes registered translations to LLVM command-line parsing.
- `registerTranslationCLOptions` registers registry-related options.

## Control Flow

Libraries create static registration objects for named translations. `mlirTranslateMain` registers/parses CLI options, selects a `Translation`, prepares input source manager/output/context, optionally registers needed dialects, and invokes the stored function.

## Dependencies

The header depends on MLIR `Operation`, `OwningOpRef`, dialect registry/context declarations via included IR headers, LLVM command-line support, optional alignment, functional callbacks, and source-manager/stream types.

## Integration Points

It is the backend registry consumed by `MlirTranslateMain.h`. Dialect libraries use it to publish import/export functions for LLVM IR, SPIR-V, or other representations.

## Risks

Registrations are global and must avoid duplicate names. Callback signatures differ in source ownership and diagnostic capabilities, so choosing the wrong alias can limit error reporting. The templated from-MLIR path assumes a specific root op and fails if the input operation differs.

## Test and Build Signals

Signals include translation registration tests, command-line parser output, root-op mismatch diagnostics, dialect registration callbacks being honored, input alignment tests where applicable, and end-to-end import/export round trips.
