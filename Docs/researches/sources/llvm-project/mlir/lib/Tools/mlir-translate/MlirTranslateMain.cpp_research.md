# Research: sources/llvm-project/mlir/lib/Tools/mlir-translate/MlirTranslateMain.cpp

## Purpose
This file implements the `mlir-translate` driver routine. It parses translation selections and tool options, opens input/output files, supports split-input processing, chains translations, and controls diagnostic/timing behavior.

## Important APIs/data structures
The exported API is `mlir::mlirTranslateMain(int argc, char **argv, llvm::StringRef toolName)`. `ErrorDiagnosticFilter` suppresses non-error diagnostics when requested. Command-line state includes input/output filenames, unregistered dialect allowance, split markers, diagnostic verification level, error-only diagnostics, and translation selections parsed by `TranslationParser`.

## Control Flow
The function registers printer, context, translation, and timing options, parses command-line arguments, initializes timing, and opens input with optional alignment from the first translation. `processBuffer` ensures null termination, then runs each requested translation in order using a fresh `MLIRContext` and `SourceMgr` per stage. Intermediate translation output is stored in strings and fed into the next stage as a memory buffer. Diagnostic verification mode ignores translation failure until expected diagnostics are checked; otherwise it installs normal or filtered source-manager diagnostics. The top-level input is processed through `splitAndProcessBuffer`, and output is kept only on success.

## Dependencies
The file depends on MLIR assembly state/options, parser, file utilities, timing, tool utilities, translation registry, LLVM InitLLVM, source manager, and output-file support.

## Integration Points
`Translation.cpp` provides the registry and command-line parser used here. Concrete translations register before command-line parsing and are selected as positional options. Split processing follows shared MLIR tool conventions.

## Risks
Only the first requested translation controls input alignment. Every translation stage receives a fresh context, so dialect state and context options do not persist across chained stages except through serialized text. Diagnostic verification writes translation output to the final output stream path, not intermediate streams, by design for test checking.

## Test/build signals
Tests should cover single and chained translations, split input/output markers, diagnostic verification levels, error-only diagnostics, unregistered dialect allowance, timing option plumbing, and aligned input handling. Build requires registry symbols from `Translation.cpp`.
