# Research: sources/llvm-project/mlir/lib/Tools/mlir-translate/Translation.cpp

## Purpose
This file implements the `mlir-translate` translation registry and registration wrappers. It lets clients register file-to-file, source-to-MLIR, and MLIR-to-output translations that become command-line selectable options.

## Important APIs/data structures
`TranslationOptions` owns the shared `-no-implicit-module` option for MLIR-input translations. A static `llvm::StringMap<Translation>` stores registered translations. `TranslateRegistration`, `TranslateToMLIRRegistration`, and `TranslateFromMLIRRegistration` constructors wrap client callbacks into a common `TranslateFunction`. `TranslationParser` exposes registered names as command-line literals.

## Control Flow
`registerTranslation` inserts a named translation and aborts on duplicate registration or empty callbacks. To-MLIR registrations append dialect registries, call client parsers, verify the resulting operation, and print MLIR. From-MLIR registrations append dialect registries, parse input with or without an implicit module based on command-line options, verify, then call the client emitter. `TranslationParser` snapshots the registry into command-line options and sorts help output before printing.

## Dependencies
It depends on translation public headers, MLIR asm state, verifier, parser utilities, LLVM managed statics, command-line parsing, source manager, and optional alignment support.

## Integration Points
`MlirTranslateMain.cpp` calls `registerTranslationCLOptions` and uses `TranslationParser` for positional translation selection. Concrete translation libraries integrate by constructing registration objects at static initialization time.

## Risks
Duplicate translation names are fatal. Static registration order affects which translations are visible when the command-line parser is constructed. The managed static options must be constructed before `-no-implicit-module` is consumed; `registerTranslationCLOptions` forces this.

## Test/build signals
Tests should verify duplicate prevention, parser option exposure, to-MLIR verification failure behavior, from-MLIR implicit module control, dialect registry appending, and sorted help output. Build signals include successful linkage with parser and verifier utilities.
