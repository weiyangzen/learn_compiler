# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/TemplatingUtils.h

## Purpose
Provides the tiny text-template engine used by IRDL-to-C++ generation.

## Important APIs/data structures
`mlir::irdl::detail::dictionary` maps replacement names to `SmallString<8>`, and `Template` tokenizes raw template text into literal and replacement tokens split by `__` delimiters.

## Control Flow
Construction scans the input string, alternating literal tokens and replacement-key tokens. `render` walks the stored bytecode and writes literals or replacement values to the output stream.

## Dependencies
Uses LLVM `StringRef`, `StringMap`, `SmallString`, raw streams, `llvm_unreachable`, and C++ `variant`/`vector`.

## Integration Points
All templates in `Templates/*.txt` are embedded as raw string literals and rendered through this utility from `IRDLToCpp.cpp`.

## Risks
Missing replacement keys are only diagnosed under `!NDEBUG`; release builds dereference the end iterator if a key is absent. The delimiter scheme cannot emit literal `__NAME__` patterns without splitting them.

## Test/build signals
Unit-style tests should cover literal-only templates, multiple replacements, empty replacement names, missing keys in assertions-enabled builds, and repeated render calls.
