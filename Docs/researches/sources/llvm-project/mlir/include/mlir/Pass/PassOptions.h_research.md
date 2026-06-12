# Research: sources/llvm-project/mlir/include/mlir/Pass/PassOptions.h

## Purpose
This header implements pass and pipeline option storage, parsing, printing, and LLVM command-line parser integration. It gives pass authors typed options while keeping pass option containers type-erased for registry and help output.

## Important APIs/Data Structures
- `detail::PassOptions` owns type-erased `OptionBase` entries and parses/prints key-value option strings.
- `PassOptions::Option<DataType>` wraps `llvm::cl::opt` and tracks whether a value was explicitly assigned.
- `PassOptions::ListOption<DataType>` wraps `llvm::cl::list` with MLIR-specific comma-separated parsing.
- `PassPipelineOptions<T>` is the CRTP base for pipeline option structs; `EmptyPipelineOptions` is the no-option default.
- LLVM `cl::parser` specializations support `std::vector`, `SmallVector`, and `OpPassManager` option values.

## Control Flow
Option objects register themselves with their parent `PassOptions`. `parseFromString` converts textual options into LLVM command-line occurrences under a subcommand. List options parse top-level comma-separated elements while respecting nested delimiters. Printing emits parseable option text and omits list defaults when they match.

## Dependencies
The header depends on MLIR support aliases, LLVM command-line utilities, function extras, strings, memory, and pass-manager declarations. `OpPassManager` option parsing integrates with textual pass pipeline parsing.

## Integration Points
`Pass::Option` and `Pass::ListOption` inherit these templates. TableGen-generated pass option structs use this API. `PassRegistry` uses option printing and parsing for registered passes and pipelines, and command-line parsers use the LLVM `cl` specializations.

## Risks
Options cannot be positional or sink options. `ListOption<string>` has a documented limitation where `option=""` becomes an empty list rather than a one-element empty-string list. Parser/printing behavior depends on available stream operators or parser `print` methods. Incorrect default tracking can make pipeline text unstable.

## Test/Build Signals
Tests should cover scalar options, list options with nested delimiters, string escaping, nested `PassOptions`, vector and `SmallVector` parsers, `OpPassManager` option parsing/printing, default omission, copy of option values, and help width generation.
